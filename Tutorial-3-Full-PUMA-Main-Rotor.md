# PUMA full main rotor model

In this tutorial will be animating a full aeroelastic model of the main rotor of an
[Aérospatiale SA 330 Puma][1] helicopter. The full model of the PUMA is
available through the MBDyn website [here][2] (scroll down to the "Applications"
section), while the model that we will be using is distributed with the
**mbdyn-blender** add-on, in the `tests/puma_rotor` directory of the repository.

## Simulate the model and locate the results file
The files main input file for the model is called `puma-4blade-elastic`.
As was the case in the [helicopter blade analysis tutorial][5], the NetCDF
output is enabled by activating the related option in the `control data`
section of the input file

```
begin: control data;
	...
	output results: netcdf;
 end: control data;
```

Again, this is not strictly necessary, but let's say highly recommended: 
it speeds up considerably the loading of the [MBDyn][3] output, and it 
enables plotting of variables directly in [Blender][4].

As shown in the other tutorials, after you have simulated the model, you want
to import first the `.nc` or `.mov` file, and then the `.log` file, in order
to give the add-on all the necessary information about the [MBDyn][3] model 
structure. 

## Import nodes and elements
Switch to the Scene Property panel and scroll down until you see the [MBDyn][3] 
nodes and elements lists. Click on the `Add nodes to scene` button to import all
the nodes as empty axex. You should get something similar to what is shown in the
following picture
- - -
[![MBDyn nodes imported as empties][empties]][empties]
- - -

TO BE COMPLETED SOON! Thanks for your patience :)

  [1]: https://en.wikipedia.org/wiki/A%C3%A9rospatiale_SA_330_Puma
  [2]: https://www.mbdyn.org/?Documentation___Official_Documentation___Examples
  [3]: https://www.mbdyn.org/
  [4]: https://www.blender.org/
  [5]: https://github.com/zanoni-mbdyn/mbdyn-blender/wiki/Tutorial-2-Helicopter-Blade-Flapping-Analysis

  [empties]: images/tutorials/puma/nodes_empties.png "MBdyn nodes imported as empties"
