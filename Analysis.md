A `NeuronAnalysis` base class provides a framework for implementing common analyses applied to individual neurons.

## Existing classes

### DendriteDiameter
Returns the median dendrite diameter at a given distance from the soma. See the full [tutorial][denddiam](`tutorials/tutorial_DendriteDiameter.m`) for more information

```matlab
% Import two horizontal cells
c4568 = Neuron(4568, 'i');
c28 = Neuron(28, 'i');

% Here's the primary dendrite diameter analysis:
a = DendriteDiameter(c28);
a.plot();
```

### DendriticFieldHull 
Estimates dendritic field as a convex hull.

```matlab
% Import two horizontal cells
c4568 = Neuron(4568, 'i');
c28 = Neuron(28, 'i');

% Run the analysis
a = DendriticFieldHull(c4568);
% Plot the results
a.plot();

% A second example
b = DendriticFieldHull(c28);
b.plot()
```
Many neurons have axons that can interfere with these analyses, as is clear in c28 above. To remove an axis before analysis:

```matlab
axonCheck(c28);
% Remove the axon with the data brush option (toolbar) next click on the
% cell body. This makes the cell the currently active object (might need to
% first select the mouse button on the toolbar)
xy = xyFromPlot(gco);
% xy is the new, axonless matrix of annotation locations

% Get the dendritic field hull and return a plot. The object returned
% stores your xy values so you won't have to remove the axon again later.
b = DendriticFieldHull(c28, xy);
b.plot()
```

## Custom classes
To create a new analysis, subclass `sbfsem.analysis.NeuronAnalysis` and edit the `doAnalysis` and `visualize` methods.

## Functions
Several analyses live outside `sbfsem.analysis.NeuronAnalysis`. These are well commented but not documented and live in `sbfsem\util\analysis` [folder][util]. Some examples:
- IPL depth estimates (`iplDepth.m`) - estimates stratification relative to Boundary Surface annotations
- IE Ratio (`ieRatio.m`) - simple metric comparing bipolar and amacrine cell input
- Tortuosity (`tortuosity.m`) - quantifies the extent to which a branch diverges from a straight line ([tutorial][tortuosity]). 
- Dendrite Segmentation (`dendriteSegmentation.m`) - split a neuron into non-branching segments (used by rendering algorithm).


## Volume Registration
Small misregistrations can be corrected for through the `branchRegistration.m` function. The calculates the offset between all connected annotations spanning two adjacent sections. The median XY offset will be saved to a single file per volume (see example [here][datafolder]) and applied to each imported neuron when converting XY locations from pixels to microns. This means the `VolumeX` and `VolumeY` node properties will be accurate, but the `XYZum` property will have the XY translation applied.

```matlab
% branchRegistration(source, [sectionA sectionB], saveMode, visualize)
% Test the analysis to ensure accuracy. This will plot the XY offsets (in pixels)
branchRegistration('i', [1554 1555], false, true);
% If the plot looks good, run again and save the output
branchRegistration('i', [1554 1555], true);
```
Once saved to the XY_OFFSET file (in data folder), this cannot be reversed. For this reason, add every registration applied to a single [script][registration]. This way the xy offset values can be reset and reapplied.

[util]: https://github.com/sarastokes/SBFSEM-tools/tree/master/util/analysis
[registration]: https://github.com/sarastokes/SBFSEM-tools/blob/master/data/NeitzInferiorMonkeyRegistration.m
[datafolder]: https://github.com/sarastokes/SBFSEM-tools/tree/master/data
[denddiam]: https://github.com/sarastokes/SBFSEM-tools/blob/master/tutorials/tutorial_DendriteDiameter.m
[tortuosity]: https://github.com/sarastokes/SBFSEM-tools/blob/master/tutorials/tutorial_Tortuosity.m