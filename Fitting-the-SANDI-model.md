With this tutorial you can learn how to fit the [SANDI model](https://www.sciencedirect.com/science/article/pii/S1053811920303220) to a sample dataset.

# 1. Prepare dataset

We will use the sample dataset available from the [test repository](https://drive.google.com/drive/folders/1FJ-mg-UOmH9HFnBYWrlqJ00vT1FMHwY2?usp=sharing) (These data were kindly provided by Dr. Andrada Ianus and were acquired at Shemesh Lab).

After unzipping, the directory will look like as follows:

```
└── Test_data
    ├── brain_mask.nii.gz
    ├── bvals.bval
    ├── bvecs.bvec
    ├── raw_data.nii.gz
```

# 2. DWI preprocess

Usually DWI images need some preprocessing (e.g., eddy current correction, head movement correction, and skull stripping).
You need to perform these pre-preprocessing steps before fitting the model. 

Assuming this pre-processing has already been done for this sample dataset, we skip those and we provide only some last supplementary steps that are specific to the SANDI model.

# 3. Fitting the model to the data

Now, you are in the directory `Test_data`.

Run the Python interpreter (of course, ipython is your best friend),

```bash
$ python
```

In the Python shell, import the AMICO library and setup/initialize the framework:

```python
>>> import amico
>>> amico.core.setup( ndirs=1 )
```

Note that this setup/initialization step is necessary only once.

## Load the data
Now, you can tell AMICO the location/directory containing all the data for this study/subject:

```python
>>> ae = amico.Evaluation(".", ".")
```

The Rician Noise debias has been already done on this dataset so we set it to 'False' but in case you need it for your dataset you can use the two lines below

```python
>>> ae.set_config("doDebiasSignal",False)
>>> #ae.set_config( 'DWI-SNR', 30.0 ) <-- if you change to "True" line before
```

To fit the SANDI model you also need to perform a directional average on your data as follow

```python
>>> ae.set_config('doDirectionalAverage', True)
```

You can generate the scheme file from the bvals/bvecs files and values of delta and small_delta of your acquisition as follows:

```python
>>> delta = 0.020           # time between pulses [s]
>>> small_delta = 0.0055    # pulses duration in [s]
>>> TE = 0.030              # echo time if different from delta+small_delta [s] (optional)
>>> amico.util.sandi2scheme("bvals.bval","bvecs.bvec", delta, small_delta, TE_data=TE, schemeFilename ="SANDI_scheme.txt", bStep=100)

-> Writing scheme file to [ SANDI_scheme.txt ]
'SANDI_scheme.txt'
```

Note that TE is not mandatory and if not provided it will be computed internally as the sum of delta and small_delta. Moreover, in case delta and small_delta (and echo time) have different values for different directions and/or shell the corresponding files can be provided in the same format as "bvals.bval"

Load the data:

```python
>>> ae.load_data(dwi_filename="raw_data.nii.gz",scheme_filename="SANDI_scheme.txt",mask_filename="brain_mask.nii.gz", b0_thr = 10)

-> Loading data:
	* DWI signal...
		- dim    = 128 x 128 x 50 x 81
		- pixdim = 1.875 x 1.875 x 2.500
	* Acquisition scheme...
		- 81 samples, 2 shells
		- 9 @ b=0 , 24 @ b=700.0 , 48 @ b=2000.0
	* Binary mask...
		- dim    = 128 x 128 x 50
		- pixdim = 1.875 x 1.875 x 2.500
		- voxels = 5478
   [ 0.2 seconds ]
```

## Compute the response functions
Set model for SANDI and generate the response functions for all the compartments:

```python
>>> ae.set_model("SANDI")
>>> ae.generate_kernels(regenerate=True, ndirs=1 )

-> Creating LUT for "SANDI" model:
   [ XXX seconds ]
```

Note that you need to compute the reponse functions only once per study; in fact, scheme files with same b-values but different number/distribution of samples on each shell will result in the same precomputed kernels (which are actually computed at higher angular resolution). The function `generate_kernels()` does not recompute the kernels if they already exist, unless the flag `regenerate` is set, e.g. `generate_kernels( regenerate = True )`.

Load the precomputed kernels (at higher resolution) and adapt them to the actual scheme (distribution of points on each shell) of the current subject:

```python
>>> ae.load_kernels()

-> Resampling LUT for subject:
   [ 52.2 seconds ]
```

## Model fit
It takes a little time depending on the number of voxels.

Now you need to set the regularisation parameters according to your data and if you need to apply L1 or L2 regularization or a combination of both.

```python
>>> lambda1 = 0         # lambda1 <-- L1 regularization term (MUST be varied according to data)
>>> lambda2 = 5.0E-3    # lambda2 <-- L2 regularization term (MUST be varied according to data)
>>> ae.set_solver( lambda1=0, lambda2=5.0E-3 ) 
>>> ae.fit()

-> Fitting "SANDI" model to XXXX voxels:
   [ 00h 00m 09s ]
```

Finally, save the results as NIfTI images:

```python
>>> ae.save_results(save_dir_avg=True)

-> Saving output to "AMICO/SANDI/*":
	- configuration  [OK]
	- FIT_De.nii.gz  [OK]
	- FIT_Din.nii.gz  [OK]
	- FIT_fextra.nii.gz  [OK]
	- FIT_fneurite.nii.gz  [OK]
	- FIT_fsoma.nii.gz  [OK]
	- FIT_Rsoma.nii.gz  [OK]
   [ DONE ]
```

Well done!!

# 4. View results

You will find the estimated parameters of the SANDI model, i.e. , in the subdirectory `AMICO/SANDI`.


```bash
$ ls AMICO/SANDI/
FIT_De.nii.gz		FIT_fextra.nii.gz	FIT_Rsoma.nii.gz	config.pickle
FIT_Din.nii.gz		FIT_fneurite.nii.gz	FIT_fsoma.nii.gz
```

Open them with your favorite viewer. Congratulations!!
