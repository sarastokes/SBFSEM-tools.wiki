A `NeuronAnalysis` base class provides a framework for implementing common analyses applied to individual neurons.

## Existing classes
See `Tutorial.m` or the code comments for information on these existing analysis classes:

### PrimaryDendriteDiameter
Returns the median dendrite diameter at a given distance from the soma.

```matlab
% Import two horizontal cells
c4568 = Neuron(4568, 'i');
c28 = Neuron(28, 'i');

% Here's the primary dendrite diameter analysis:
a = PrimaryDendriteDiameter(c28);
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
Many neurons have axons that can interfere with the dendritic diameter analysis, as is clear in c28 above. To remove an axis before analysis:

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
Several analyses live outside `sbfsem.analysis.NeuronAnalysis` (probably a sign this needs to be rewritten). These are well commented but not documented and live in `sbfsem\util\analysis` [folder][util]. Some examples:
- IPL depth estimates (`iplDepth.m`) - estimates stratification relative to Boundary Surface annotations
- IE Ratio (`ieRatio.m`) - compares bipolar and amacrine cell input
- Dendrite Segmentation (`dendriteSegmentation.m`) - split a neuron into non-branching segments (used by rendering algorithm).


[util]: https://github.com/sarastokes/SBFSEM-tools/tree/master/util/analysis