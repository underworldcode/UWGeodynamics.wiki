# Menu
* [Home][home]
* Using Docker containers
    - [Docker Container / Kitematic][gettingstarted]
    - [Running on Pawsey Magnus][magnus]
* [Local Installation](https://github.com/rbeucher/UWGeodynamics/wiki/Local\ Install)
    - [Requirements](https://github.com/rbeucher/UWGeodynamics/wiki/Local\ Install#requirements)
    - [Local Installation](https://github.com/rbeucher/UWGeodynamics/wiki/Local\ Install#local-installation)
    - [Installation on NCI-Raijin]((https://github.com/rbeucher/UWGeodynamics/wiki/Local\ Install#installation-on-nci-raijin)
* Manual
    - [Using SI units][Units]
    - [Scaling a model][Scaling]
    - [Creating a Model][The_Model]
    - [Defining Materials and 2D Shapes][Materials2D]
    - [Defining Materials and 3D Shapes][Materials3D]
    - [Defining Rheologies][Rheologies]
    - [Defining Mechanical Boundary Conditions][MechanicalBCs]
    - [Defining Thermal Boundary Conditions][ThermalBCs]
    - [Defining Frictional boundaries][FrictionalBCs]
    - [Running a Model][RunModel]
    - [Restarting a Model][Restart]
    - [Saving data][SavingData]
    - [Tracking with Passive tracers][PassiveTracers]
    - [Visugrids][Visugrids]
    - [Static vs Deforming Mesh][StaticVsDeformingMesh]
    - [Quick Visualisation][Viz]
    - [Modeling Melt][Melt]
    - [Setting up a 3D Model][3D]
    - [Personalising UWGeodynamics][configureUWGeo]
* Examples (Classic Underworld examples)
    - [Steady State heat][steadystateheat]
    - [Convection][convection]
    - [Blankenbach Benchmark][blankenbach]
    - [Stokes sinker][stokessinker]
    - [Slab Subduction][slabsubduction]
    - [Stress condition][stresscondition]
    - [Pure Shear example][pureshear]
* Tutorials (Geodynamic problems)
    - [1 Simple Rift][rift]
    - [2 Melt][melttuto]
    - [3 Sandbox Extension][sandboxextension]
    - [4 Sandbox Compression][sandboxcompression]
    - [5 Simple Convergence][simpleconvergence]
    - [6 Simple Surface Processes][simplespm]
    - [7 Simple 3D Model][simple3d]
    - [7 ViscoElastic][viscoelastic]
* Parallelisation
    
[home]: https://github.com/rbeucher/UWGeodynamics/wiki
[gettingstarted]: https://github.com/rbeucher/UWGeodynamics/wiki/Getting_started
[install]: https://github.com/rbeucher/UWGeodynamics/wiki/Install
[mpirun]: https://github.com/badlands-model/pyBadlands/wiki/Using-mpirun
[raijininstall]: https://github.com/rbeucher/UWGeodynamics/wiki/Local_install
[magnus]: https://github.com/rbeucher/UWGeodynamics/wiki/Magnus

[units]: https://github.com/rbeucher/UWGeodynamics/wiki/Units
[scaling]: https://github.com/rbeucher/UWGeodynamics/wiki/Scaling
[Units]: https://github.com/rbeucher/UWGeodynamics/wiki/Units
[Scaling]: https://github.com/rbeucher/UWGeodynamics/wiki/Scaling
[The_Model]:https://github.com/rbeucher/UWGeodynamics/wiki/The_Model
[Materials2D]:https://github.com/rbeucher/UWGeodynamics/wiki/Materials
[Materials3D]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/development/examples/1_24_Define_3D_volumes.ipynb
[Rheologies]:https://github.com/rbeucher/UWGeodynamics/wiki/Rheologies
[MechanicalBCs]:https://github.com/rbeucher/UWGeodynamics/wiki/MechanicalBCs
[ThermalBCs]:https://github.com/rbeucher/UWGeodynamics/wiki/ThermalBCs
[FrictionalBCs]:https://github.com/rbeucher/UWGeodynamics/wiki/FrictionalBCs
[RunModel]:https://github.com/rbeucher/UWGeodynamics/wiki/RunModel
[Restart]:https://github.com/rbeucher/UWGeodynamics/wiki/Restart
[SavingData]:https://github.com/rbeucher/UWGeodynamics/wiki/SavingData
[PassiveTracers]:https://github.com/rbeucher/UWGeodynamics/wiki/PassiveTracers
[Visugrids]:https://github.com/rbeucher/UWGeodynamics/wiki/Visugrids
[StaticVsDeformingMesh]:https://github.com/rbeucher/UWGeodynamics/wiki/StaticVsDeformingMesh
[Viz]:https://github.com/rbeucher/UWGeodynamics/wiki/Viz
[Melt]:https://github.com/rbeucher/UWGeodynamics/wiki/Melt
[3D]:https://github.com/rbeucher/UWGeodynamics/wiki/3D
[configureUWGeo]:https://github.com/rbeucher/UWGeodynamics/wiki/configureUWGeo

    

[steadystateheat]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/1_01_Steady_State_Heat.ipynb
[convection]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/1_02_Convection_Example.ipynb
[blankenbach]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/1_03_BlankenbachBenchmark.ipynb
[stokessinker]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/1_05_StokesSinker.ipynb
[slabsubduction]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/1_07_SlabSubduction.ipynb
[stresscondition]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/1_20_ColumnsTractionBottom.ipynb
[pureshear]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/examples/2_09_ShearBandsPureShear.ipynb


[rift]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_1_ThermoMechanical_Model.ipynb
[melttuto]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_2_Melt.ipynb
[sandboxextension]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_3_SandboxExtension_static_mesh.ipynb
[sandboxcompression]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_4_NumericalSandboxCompression.ipynb
[simpleconvergence]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_5_Convergence_Model.ipynb
[simplespm]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_6_Simple_Surface_Processes.ipynb
[simple3d]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_7_3D_Lithospheric_Model.ipynb
[viscoelastic]: http://nbviewer.jupyter.org/github/rbeucher/UWGeodynamics/blob/master/tutorials/Tutorial_8_Subduction_ViscoElastic.ipynb
