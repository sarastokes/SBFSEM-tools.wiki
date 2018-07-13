The approach taken by SBFSEM-tools is to maximize accuracy without relying on smoothing or fitting, which can misrepresent morphology or alter the location relative to other rendered neurons. Thus accurate image registration of the EM volume is key, though there are several [methods][registration] for fixing minor misregistrations.

### Polygon meshes
Disc annotations are built by rendering each set of connected points as a cylinder. I'm putting together a [tutorial][renderTutorial] to explain the algorithms and geometry involved in creating these renders.

```matlab
% Import a neuron (horizontal cell)
c2795 = Neuron(2795, 'i');
% Build the model (only needs to be done once)
c2795.build();
% Render the model in a new figure
c2795.render();

% Render a 2nd neuron and add to the existing figure
c619 = Neuron(619, 'i');
c619.build();
% Add to the existing figure, specify a color
c619.render('ax', gca, 'FaceColor', [0 0.8 0.6]);
```

Currently synapses can be added to renders from the command line, but not from RenderApp. There's a full [tutorial][synapseTutorial] on adding synapses.

### Volumetric rendering
Closed curve annotations are rendered as a volume (like TrakEM).
```matlab
% Import a neuron (L/M-cone)
c2542 = Neuron(2542, 'i');
% By default, models are created for Disc annotations 
# so ClosedCurve must be specified.
c2542.build('ClosedCurve');
c2542.render();
```

### Cone pedicle outlines
Outlines of single ClosedCurve annotations can be added to a render using the `'outline'` render type.
```matlab
% Import an L/M-cone
c5751 = Neuron(5751, 'i');
% Import a neighboring S-cone
c5752 = Neuron(5752, 'i');
% Build the models as outlines
c5751.build('outline'); c5752.build('outline');
% Plot both to a single figure
c5751.render('EdgeColor', 'k');
c5752.render('ax', gca, 'FaceColor', [0, 0.4, 1],...
    'FaceAlpha', 0.1, 'EdgeColor', [0 0.4, 1]);
```

This can get tedious if you're working with more than a few cones. The [ConeMosaic][coneMosaic] class streamlines this process by querying the database for every annotation labeled `lmTRACE`, `sTRACE` or `uTRACE` which mark LM-cones, S-cones and unknown cones, respectively. Many of the cones in NeitzInferiorMonkey are labeled this way.
```matlab
% Create an instance of the ConeMosaic class
mosaic = sbfsem.ConeMosaic('i');
% Get all the cones and plot them:
mosaic.getCones();
mosaic.plotAll();
```

To specify a single cone type, use 'LM', 'S' or 'U' to target LM- cones, S-cones and unidentified cones, respectively:
```matlab
% Alternatively, you can get only one type:
mosaic = sbfsem.ConeMosaic('i');
% Get only the S-cones and plot them:
mosaic.getCones('S');
mosaic.plot('S');
% Get the LM-cones, add them to existing figures
mosaic.getCones('LM');
mosaic.plot('LM', gca);
```

### IPL Boundary Surfaces
The IPL-GCL and IPL-INL boundary markers are represented by the `sbfsem.builtin.INLMarker` and `sbfsem.builtin.GCLMarker` classes, respectively. Both are subclasses of [BoundaryMarker][IPLMarker] and share all public methods and properties.

```matlab
% Create a surface from INL-IPL or INL-GCL boundary markers
inl = sbfsem.builtin.INLBoundary('i');

% To load boundary marker locations from OData
inl.update();

% Create a surface from the marker locations
inl.doAnalysis();

% Plot the surface:
plot(inl);
% To see the surface with the raw data
plot(inl, 'showData', true);

% You can alsow change the surface resolution (default=100)
inl.doAnalysis(50);
```

## Export

### COLLADA (.dae)
Additional mesh processing is possible in Matlab but easier in a 3D rendering program. You can export renders as `.dae` files from the Export menu of RenderApp.

From the command line, individual neurons can be exported without first rendering into a figure like so:
```matlab
% Import and build a 3D model
c2795 = Neuron(2795, 'i');
c2795.build();
% A UI will open allowing you to select a folder
c2795.dae('FileName.dae');
```
A figure containing mutliple renders can be converted with:
```matlab
exportSceneDAE(gca, 'filename.dae');
```

A good open source program for working with 3D models in [Blender][BLENDER]. In Blender, import a .dae file from the menu bar with File->Import-> COLLADA (.dae).

### SWC
Neurons can also be exported in the [SWC][SWC] file format. 

```matlab
c2795 = Neuron(2795, 'i');
# Convert the neuron morphology into SWC format
x = sbfsem.io.SWC(c2795);
# Write to a .swc file
x.save();
```

The SWC format enables use with a wide range of open source programs (NEURON and the [TREES toolbox][TREES] are two excellent examples). An alternative rendering method to explore is using [swc2vtk][SWC2VTK] in Python to convert `.swc` files to `.vtk` files readable by programs like [ParaView][PARAVIEW]. 

## See also
The existing 3D rendering tools for Viking ([VikingPlot][VIKINGPLOT] and [VikingView][VIKINGVIEW]) fit the annotation data to geometric primitives.


[BLENDER]: https://blender.org
[VIKINGPLOT]: http://connectomes.utah.edu
[VIKINGVIEW]: http://connectomes.utah.edu
[synapseTutorial]: https://github.com/sarastokes/SBFSEM-tools/blob/master/tutorials/tutorialSynapseRender.m
[coneMosaic]: https://github.com/sarastokes/SBFSEM-tools/blob/master/+sbfsem/ConeMosaic.m
[renderTutorial]: https://github.com/sarastokes/SBFSEM-tools/blob/master/tutorials/cylinderRender.mlx
[IPLMarker]: https://github.com/sarastokes/SBFSEM-tools/blob/master/+sbfsem/+builtin/BoundaryMarker.m
[registration]: https://github.com/sarastokes/SBFSEM-tools/tree/master/util/registration
[SWC]: www.research.mssm.edu/cnic/swc.html
[SWC2VTK]: https://github.com/DaisukeMiyamoto/swc2vtk
[PARAVIEW]: https://paraview.org
[NEURON]: https://neuron.yale.org
[TREES]: www.treestoolbox.org