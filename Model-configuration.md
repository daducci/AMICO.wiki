You can set models parameters by calling the `set()` method after selecting the model you want to fit:

```Python
import amico

ae = amico.Evaluation()
ae.set_model('MODEL_NAME')
ae.model.set(param1, param2)
```

## NODDI parameters
__`dPar`__<br>Parallel diffusivity [mm^2/s]. (default is `1.7E-3`)

__`dIso`__<br>Isotropic diffusivity [mm^2/s]. (default is `3.0E-3`)

__`IC_VFs`__<br>Intra-cellular volume fractions. (default is `np.linspace(0.1, 0.99, 12)`)

__`IC_ODs`__<br>Intra-cellular orientation dispersions. (default is `np.hstack((np.array([0.03, 0.06]), np.linspace(0.09, 0.99, 10)))`)

__`isExvivo`__<br>Is ex-vivo data. (default is `False`)

## SANDI parameters
__`d_is`__<br>Intra-soma diffusivity [mm^2/s]. (default is `3.0E-3`)

__`Rs`__<br>Radii of the soma [meters]. (default is `np.linspace(1.0, 12.0, 5) * 1E-6`)

__`d_in`__<br>Intra-neurite diffusivities [mm^2/s]. (default is `np.linspace(0.25, 3.0, 5) * 1E-3`)

__`d_isos`__<br>Extra-cellular isotropic mean diffusivities [mm^2/s]. (default is `np.linspace(0.25, 3.0, 5) * 1E-3`)

## ActiveAx parameters
__`d_par`__<br>Parallel diffusivity [mm^2/s]. (default is `0.6E-3`)

__`Rs`__<br>Radii of the axons [meters]. (default is `np.concatenate(([0.01], np.linspace(0.5, 8.0, 20)) * 1E-6`)

__`d_perps`__<br>Perpendicular diffusivity(s) [mm^2/s]. (default is `np.array([1.19E-3, 0.85E-3, 0.51E-3, 0.17E-3])`)

__`d_isos`__<br>Isotropic diffusivity(s) [mm^2/s]. (default is `np.array([2.0E-3])`)


