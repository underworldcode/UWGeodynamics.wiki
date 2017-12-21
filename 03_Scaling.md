
# Scaling in UWGeodynamics


Model can be scaled using a series of scaling coefficients


```python
import UWGeodynamics as GEO
```



The default scaling coefficients are defined as follow


```python
GEO.scaling.scaling
```

The scaling value can be changed by accessing each scaling coefficient as follow


```python
u = GEO.u

GEO.scaling.scaling["[length]"] = 3.0 * u.kilometer
```


```python
GEO.scaling.scaling
```

The value is automatically converted to the base unit (meter).

## Scaling a Model

To scale a model, the user must define a serie of characteristic physical values and assign them to the scaling object. 

Arguments with units will be scaled by the UWGeodynamics functions.


```python
KL = 100 * u.kilometer
Kt = 1. * u.year
KM = 3000. * u.kilogram
KT = 1200. * u.degK

GEO.scaling.scaling["[length]"] = KL
GEO.scaling.scaling["[time]"] = Kt
GEO.scaling.scaling["[mass]"]= KM
GEO.scaling.scaling["[temperature]"] = KT
```

## Tools

It is sometime necessary to scale or convert values back to units.

We provide 2 function to process the conversion:


```python
GEO.nonDimensionalize
GEO.Dimensionalize
```

The nonDimensionalize function is also available as:

### Example

1. define a length of 300 kilometers. 
2. use the GEO.nd function to scale it.
3. convert the value back to SI units.


```python
length = 300. * u.kilometers
scaled_length = GEO.nd(length)
length_meters = GEO.Dimensionalize(scaled_length, u.meters)
```


```python
length
```


```python
scaled_length
```


```python
length_meters
```
