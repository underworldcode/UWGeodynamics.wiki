
# Frictional Boundaries

Frictional Boundaries can be set as follow:

```python
Model.set_frictional_boundary(left=True, 
                              right=True, 
                              bottom=True, 
                              top=False, 
                              friction=19.0, 
                              thickness=3)
```

Where *left*, *right*, *top*, *bottom*, parameters are the side you want to apply a 
frictional boundary condition on.
*friction* is the angle of friction (in degrees).
*thickness* is the thickness of the boundary.