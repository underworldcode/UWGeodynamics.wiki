
# Scaling in UWGeodynamics


Model can be scaled using a series of scaling coefficients


```python
>>> import UWGeodynamics as GEO
```

The default scaling coefficients are defined as follow:

| Dimension   | value       |
|-------------|-------------|
|[mass]       |	1.0 kilogram|
|[length]     |	1.0 meter   |
|[temperature]|	1.0 kelvin  |
|[time]       |	1.0 second  |
|[substance]  |	1.0 mole    |

The scaling value can be changed by accessing each scaling coefficient as follow

```python
>>> u = GEO.u
>>> 
>>> GEO.scaling_coefficients["[length]"] = 3.0 * u.kilometer
>>> GEO.scaling_coefficients["[mass]"] = 4.0 * u.kilogram
>>> GEO.scaling_coefficients["[temperature]"] = 273.15 * u.degK
>>> GEO.scaling_coefficients["[time]"] = 300 * u.years
```

The unit entered are checked internally and an error is raised if the units are incompatible.
The value is automatically converted to the base units (meter, second, degree, etc).

## Scaling a Model

To scale a model, the user must define a serie of characteristic physical values and assign them to the scaling object.

Arguments with units will be scaled by the UWGeodynamics functions.

```python
>>> KL = 100 * u.kilometer  # Characteristic length
>>> Kt = 1. * u.year        # Characteristic time
>>> KM = 3000. * u.kilogram # Characteristic mass
>>> KT = 1200. * u.degK     # Characteristic temperature
>>> 
>>> GEO.scaling_coefficients["[length]"] = KL
>>> GEO.scaling_coefficients["[time]"] = Kt
>>> GEO.scaling_coefficients["[mass]"]= KM
>>> GEO.scaling_coefficients["[temperature]"] = KT
```

## Tools

It is sometime necessary to scale or convert values back to units.

We provide 2 function to process the conversion:


```python
>>> GEO.nonDimensionalize
>>> GEO.Dimensionalize
```

The nonDimensionalize function is also available as:

### Example

1. define a length of 300 kilometers. 
2. use the GEO.nd function to scale it.
3. convert the value back to SI units.


```python
>>> length = 300. * u.kilometers
>>> scaled_length = GEO.nd(length)
>>> length_meters = GEO.Dimensionalize(scaled_length, u.meters)
```
