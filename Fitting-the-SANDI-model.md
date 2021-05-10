With this tutorial you can learn how to fit the [SANDI model](https://www.sciencedirect.com/science/article/pii/S1053811920303220) to a sample dataset.

**IMPORTANT NOTE**
* Fitting and data requirements: the default setting we present here should be used only on data with at least 5 b shells. Although we strongly discourage it, to fit the model to data with less b shells, one or more model parameters must be fixed (e.g., for data with only 3 shells, 2 of the 5 model parameters must be fixed to a reasonable value). 
* Interpretation: the interpretation of the compartments of this model as meaningful biological structures holds under specific assumptions that can be valid in specific experimental regimes (see [Palombo et al 2020](https://www.sciencedirect.com/science/article/pii/S1053811920303220) ). In particular, for in vivo studies, diffusion time <~25 ms and some data at b>3000s/mm^2. Although we strongly discourage it, the model can be used to analyze also data outside this experimental regime, but then the biological interpretation of the model parameters should be taken vary carefully. 


# 1. Prepare dataset

We will use the sample dataset available from the [BrainHack repository](https://drive.google.com/drive/folders/1FJ-mg-UOmH9HFnBYWrlqJ00vT1FMHwY2?usp=sharing) (These data were kindly provided by Dr. Andrada Ianus and Dr. Noam Shemesh were acquired in the Preclinical MRI Lab at Champalimaud Foundation).

After unzipping, the directory will look like as follows:

```
└── SANDI_Data_BrainHack_Shared
    ├── MouseData_Slice_Mask.nii
    ├── bvals.bval
    ├── bvecs.bvec
    ├── MouseData_Slice.nii
```

# 2. DWI preprocess

Usually, DWI images need some preprocessing (e.g., eddy current correction, head movement correction, and skull stripping).
You need to perform these pre-preprocessing steps before fitting the model. 

Assuming this pre-processing has already been done for this sample dataset, we skip those and we provide only some last supplementary steps that are specific to the SANDI model.

# 3. Fitting the model to the data

Now, you are in the directory `SANDI_Data_BrainHack_Shared`.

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


**NOTE** that TE is not mandatory and if not provided it will be computed internally as the sum of delta and small_delta. Moreover, in case delta and small_delta (and echo time) have different values for different directions and/or shell the corresponding files can be provided in the same format as "bvals.bval".

Load the data:

```python
>>> ae.load_data(dwi_filename="MouseData_Slice.nii",scheme_filename="SANDI_scheme.txt",mask_filename="MouseData_Slice_Mask.nii", b0_thr = 10)

-> Loading Data:
    * DWI signal
	- dim    = 118 x 100 x 2 x 336
	- pixdim = 0.120 x 0.120 x 0.400
    * Acquisition scheme
	- 336 samples, 8 shells
	- 16 @ b=0 , 40 @ b=1000.0 , 40 @ b=4000.0 , 40 @ b=7000.0 , 40 @ b=10000.0 , 40 @ b=2500.0 , 40 @ b=5500.0 , 40 @ b=8500.0 , 40 @ b=12500.0 
    * Binary mask
	- dim    = 118 x 100 x 2
	- pixdim = 0.120 x 0.120 x 0.400
	- voxels = 8107
   [ 0.0 seconds ]

-> Preprocessing:
    * Normalizing to b0... [ min=0.00,  mean=0.47, max=3.96 ]
    * Keeping all b0 volume(s)
    * Performing the directional average on the signal of each shell... 
	- dim    = 118 x 100 x 2 x 9
	- pixdim = 0.120 x 0.120 x 0.400
    * Acquisition scheme
	- 9 samples, 8 shells
	- 1 @ b=0 , 1 @ b=1000.0 , 1 @ b=2500.0 , 1 @ b=4000.0 , 1 @ b=5500.0 , 1 @ b=7000.0 , 1 @ b=8500.0 , 1 @ b=10000.0 , 1 @ b=12500.0 
   [ 0.0 seconds ]
```

## Compute the response functions
Set model for SANDI

```python
>>> ae.set_model("SANDI")
```

Note that the dictionary provided as default inside the code was optimized for the specific acquisition of the data in SANDI_Data_BrainHack_Shared. If you need to change them you can modify the following variables:

```python
>>> d_is   = 3.0E-3                                 # Intra-soma diffusivity [mm^2/s]
>>> Rs=np.array([1.55555556e-06,3.44444444e-06,4.44444444e-06,5.33333333e-06,6.00000000e-06,6.55555556e-06,8.11111111e-06,9.55555556e-06,1.16666667e-05])                             # Radii of the soma [meters]
>>> d_in=np.array([0.00091667,0.00169444,0.003])    # Intra-neurite diffusivitie(s) [mm^2/s]
>>> d_isos=np.array([0.00036111,0.00163889,0.003])  # Extra-cellular isotropic mean diffusivitie(s) [mm^2/s]

>>> ae.model.set(d_is, Rs, d_in, d_isos) 
```

Generate the response functions for all the compartments:
```python
>>> ae.generate_kernels(regenerate=True, ndirs=1 )

-> Creating LUT for "SANDI" model:
   [ 3.9 seconds ]
```

Note that you need to compute the reponse functions only once per study; in fact, scheme files with same b-values but different number/distribution of samples on each shell will result in the same precomputed kernels (which are actually computed at higher angular resolution). The function `generate_kernels()` does not recompute the kernels if they already exist, unless the flag `regenerate` is set, e.g. `generate_kernels( regenerate = True )`.


Load the precomputed kernels (at higher resolution) and adapt them to the actual scheme (distribution of points on each shell) of the current subject:

```python
>>> ae.load_kernels()

-> Resampling LUT for subject:
   [ 0.0 seconds ]
```

## Model fit
It takes a little time depending on the number of voxels.

Now you need to set the regularisation parameters according to your data and if you need to apply L1 or L2 regularization or a combination of both.

```python
>>> lambda1 = 0         # lambda1 <-- L1 regularization term (MUST be varied according to data)
>>> lambda2 = 5.0E-3    # lambda2 <-- L2 regularization term (MUST be varied according to data)
>>> ae.set_solver( lambda1=lambda1, lambda2=lambda2 ) 
>>> ae.fit()

-> Fitting "SANDI" model to 8107 voxels:
   [ 00h 00m 08s ]
```

Finally, save the results as NIfTI images:

```python
>>> ae.save_results(save_dir_avg=True)

-> Saving output to "AMICO/SANDI/*":
	- configuration  [OK]
	- FIT_fsoma.nii.gz  [OK]
	- FIT_fneurite.nii.gz  [OK]
	- FIT_fextra.nii.gz  [OK]
	- FIT_Rsoma.nii.gz  [OK]
	- FIT_Din.nii.gz  [OK]
	- FIT_De.nii.gz  [OK]
	- dir_avg_signal.nii.gz  [OK]
	- dir_avg.scheme  [OK]
   [ DONE ]
```

Well done!!

# 4. View results

You will find the estimated parameters of the SANDI model, i.e. , in the subdirectory `AMICO/SANDI`.


```bash
$ ls AMICO/SANDI/
FIT_De.nii.gz		FIT_fextra.nii.gz	FIT_Rsoma.nii.gz	dir_avg_signal.nii.gz	config.pickle
FIT_Din.nii.gz		FIT_fneurite.nii.gz	FIT_fsoma.nii.gz.       dir_avg.scheme
```

Open them with your favorite viewer. Congratulations!!
