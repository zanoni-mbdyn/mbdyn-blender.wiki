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

` ` `
begin: control data;
	...
	output results: netcdf;
 end: control data;
` ` `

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
the nodes as empty axes. You should get something similar to what is shown in the
following picture
- - -
[![MBDyn nodes imported as empties][empties]][empties]
- - -
By selecting `Individual Origins` as the Pivot centers for scaling and rotation,
pressing `S` and dragging the mouse, the dimensions of the empties axes can be
reduced. 

OK, so now we have the first hint that we're dealing with an helicopter rotor.

In the [MBDyn][3] model, the blades are modeled with `beam3` elements, to take 
into account their deformation. We can import all the `beam3` elements at once
by going to the Scene Properties Panel, scrolling down to the [MBDyn][3] element
list, select `beam3` in the `Elements to import` dropdown menu, inserting a random
big number in the `last element to import` field and click on `Import elements
by type` button. The result is shown in the following picture
- - - 
[![MBDyn beams imported as NURBS curves][beams]][beams]
- - - 
The beam elements have been imported as NURBS curves, as explained in 
[helicopter blade analysis tutorial][5] and in the [wiki page][6] about the import
of beams. 

The plain axes empties are auxiliary objects used in the animation of `beam3` elements
that can be hidden by manually selecting them in the Scene Outline and pressing `H` or by
clicking on the small eye found next to their names. You can also use some very simple
python commands to do so from the python console:

` ` `
for obj in D.objects:
	if 'M1' in obj.name:
		obj.hide = True
` ` `

and repeating that for the second set of auxiliary objects:

` ` `
for obj in D.objects:
	if 'M2' in obj.name:
		obj.hide = True
` ` `

The same procedure can be used to import the four `rod` elements representing
the pitch links.  This time, as explained in the [wiki page][7] on the rod
joints import, the deformable elements are represented as straight 3D lines in
space.

- - -
[![MBDyn beams imported as NURBS curves][rods]][rods]
- - -

The model's base structure is already evident: if you'd so like, you can animate
the scene by pressing on `Animate scene` in the Tool Panel. The output of the
simulation consists in 2501 steps, that can take some time to load. Setting the
frequency to some around 10 (i.e. to animate one frame every 10 simulated steps)
will result in a manageable number of frames. If you'd like to output the final
result in a movie, keep in mind that you should instead select a frequency
according to the framerate of the movie. Standard framerates are 24, 25 or 29.97
fps, so (considering that the final time of the simulation is 4.5 seconds), you
should set the frequency to 2501/(4.5\*24) = 23, 2501/(4.5\*25) = 22 or
2501/(4.5\*18), respectively.

## 'Dressing up' the model
Ok so now it is time to *dress up* the model, to make it look a bit more like an
helicopter rotor :)

### Blades profile
First of all, let's grab a suitable profile for the blades. Head to
[Airfoiltools][8] and click on *NACA 5 digit airfoils* on the left sidebar.
Scroll down and download the *Selig format dat file* for the *NACA 23012 12%*
arifoil. Save the file in the blender model folder (actually, you can save it
wherever you like, but we like to keep things tidy, here).

Then, you want to select all the beam curves. You can head to the Group
Outliner, as shown in the following picture, and click on all the curve icons
next to the name of the beam groups, holding the `SHIFT` key:
- - -
[![Beam groups in Groups Outliner][beams_groups]][beams\_groups]
- - -
or you could make use some Python trickery again. First, deselect all by pressing `A`
(possibly, more than once). Then, head to the Python console and type

` ` `
for obj in D.objects:
    if 'beam' in obj.name and 'M' not in obj.name:
        obj.select = True
` ` `

Now press the `Load profile (Selig)` button in the Data Properties panel:
- - -
[![The load Selig profile operator in Data Panel][load_selig]][load\_selig]
- - -
and locate the *NACA 23012* Selig-formatted file you saved before. The profile
is automatically assigned as a bevel shape for all the selected beam curves. You
should have something similar to what is shown in the next picture
- - -
[![NACA23012 profile assigned to the beam3 curves][beam_profile_1]][beam\_profile\_1]
- - -
The airfoil profile, when it is imported, is placed on the first empty layer.
In this case, therefore, you can find it on layer 2.

If you took your time to take a look at the [MBDyn][3] model files, you might
have noticed that in file
- - -
[![Blade profile scaled and positioned][beam_profile_2][beam\_profile\_2]
- - - 


TO BE COMPLETED SOON! Thanks for your patience :)

  [1]: https://en.wikipedia.org/wiki/A%C3%A9rospatiale_SA_330_Puma
  [2]: https://www.mbdyn.org/?Documentation___Official_Documentation___Examples
  [3]: https://www.mbdyn.org/
  [4]: https://www.blender.org/
  [5]: https://github.com/zanoni-mbdyn/mbdyn-blender/wiki/Tutorial-2-Helicopter-Blade-Flapping-Analysis
  [6]: https://github.com/zanoni-mbdyn/mbdyn-blender/wiki/Beams
  [7]: https://github.com/zanoni-mbdyn/mbdyn-blender/wiki/Rod-Joints
  [8]: http://www.airfoiltools.com
  [empties]: images/tutorials/puma/nodes_empties.png "MBDyn nodes imported as empties"
  [beams]: images/tutorials/puma/beams.png "MBDyn beams imported as NURBS curves"
  [rods]: images/tutorials/puma/rods.png "MBDyn rod joints imported as 3D curves"
  [beams_groups]: images/tutorials/puma/groups_beams.png "Beam groups in Groups Outliner"
  [load_selig]: images/tutorials/puma/load_profile.png "The load Selig profile operator in Data Panel"
  [beam_profile_1]:  images/tutorials/puma/blade_profiles_1.png "NACA23012 profile assigned to the beam3 curves"
  [beam_profile_2]: images/tutorials/puma/blade_profiles_2.png "Blade profile scaled and positioned"
