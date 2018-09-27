
# Restart the Model

When checkpointing a model, the model state is not explicitely
saved, only the mesh, swarms and explicitely saved variables are...
We thus need to recreate the **Model** object before restarting it.

In practice, that means the user must run all commands preceding the
**Model.run_for** command.

When running the **Model.run_for** command *UWGeodynamics* will first check if an
output already exists in the output folder. If it does, the program
will attempt to reload the last available step.

The user can alter this behavior using the **restartStep** and **restartFolder**
arguments:

* **restartStep** is None by default. The default behaviour is to look into
  **restartFolder** for an existing output and attempt a restart from there.
  Setting it to False will overwrite any existing outputs in the *output* folder.
  If its value is an integer, this corresponds to the step number you want
  to restart from.

* **restartFolder** is the folder where the program should look for previously
  saved data. It is set to **Model.outputs** by default.


```python
import UWGeodynamics as GEO

u = GEO.u

Model = GEO.Model(elementRes=(64, 64),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))

# normal model setup

# Default (restart, restartFolder are optional in this case)
Model.run_for(2.0 * u.megayears, restartStep=True, restartFolder="your_restart_folder") 

# Restart from step 10
Model.run_for(2.0 * u.megayears, restartStep=10, restartFolder="your_restart_folder") 

# Overwrite existing outputs
Model.run_for(2.0 * u.megayears, restartStep=False) 
```


