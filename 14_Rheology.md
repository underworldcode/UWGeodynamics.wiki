
# Rheology


```python
import UWGeodynamics as GEO

u = GEO.u
```

# Viscous Rheology

## Registry / Database


```python
rh = GEO.rheologies
```


```python
rh.Brace_et_al_1980
```




    <UWGeodynamics._rheology.ViscousCreep at 0x7f686e268690>




```python
rh.Karato_and_Wu_1990
```




    <UWGeodynamics._rheology.ViscousCreep at 0x7f686e268810>



## User Defined

### Constant viscosity


```python
viscosity = 1e21 * u.pascal * u.second
viscosity = GEO.ConstantViscosity(1e21 * u.pascal * u.second)
```


```python
viscosity = GEO.ViscousCreep(preExponentialFactor=1.0, 
                             stressExponent=1.0, 
                             defaultStrainRateInvariant=1e-13 / u.second, 
                             activationVolume=0., 
                             activationEnergy=200 * u.kilojoules,
                             waterFugacity=0.0,
                             grainSize=0.0,
                             meltFraction=0.,
                             grainSizeExponent=0., 
                             waterFugacityExponent=0., 
                             meltFractionFactor=0.0,
                             f=1.0)
```


```python
viscosity.activationEnergy
```




200 kilojoule




```python
viscosity.activationEnergy = 300. * u.kilojoule
```

# Plastic Rheology (Yield)


```python
pl = GEO.yieldCriteria
```


```python
pl.Rey_et_al_2010_LowerCrust
```




    <UWGeodynamics._rheology.DruckerPrager at 0x7f6868a44290>




```python
pl.Huismans_et_al_2011_Crust
```




    <UWGeodynamics._rheology.DruckerPrager at 0x7f6868a44590>



### User Defined


```python
plasticity = GEO.DruckerPrager(cohesion=10. * u.megapascal, 
                               cohesionAfterSoftening=10. * u.megapascal, 
                               frictionCoefficient = 0.3,
                               frictionAfterSoftening = 0.2,
                               epsilon1=0.5,
                               epsilon2=1.5)
```
