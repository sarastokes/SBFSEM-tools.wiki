## RenderApp
The main user interface is `RenderApp.m`. This is designed to be as straight-forward as possible for people without MATLAB experience.

```matlab
RenderApp();
```
Choose which volume you would like to use. You can't switch volumes inside RenderApp, but you can have multiple windows open simultaneously. To skip the volume selection dialog, provide the volume name or abbreviation as an argument:

```matlab
% Open NeitzInferiorMonkey
RenderApp('i');
```

## GraphApp
The end goal for GraphApp is to be a viable alternative to exporting single neurons into [Tulip][tulip]. It still needs some work, but performs better than it's predecessor, `NodeView`. The UI controls are the same as in RenderApp.

```matlab
% Open and load in a new neuron
GraphApp(4568, 'i')
% Or pass in an existing neuron in the workspace
c4568 = Neuron(4568, 'i');
GraphApp(c4568);
```
You can also reach GraphApp from within RenderApp, by right-clicking on a Neuron in the left panel and selecting `Open View >> GraphApp`.

## Synapse Analysis UIs
There are several other UIs designed for analyzing synapse distributions. These can be reached from inside RenderApp, by right clicking on a neuron in the left checkbox panel, then choosing from one of the Views.
1. **StratificationView** - histogram of synapse distribution as a function of IPL depth.
2. **SomaDistanceView** - histogram of synapse distribution as a function of distance from the soma.


GraphApp
<img src="https://github.com/sarastokes/SBFSEM-tools/blob/master/docs/c1441_graphapp.png?raw=true" width="400">

RenderApp
<img src="https://github.com/sarastokes/SBFSEM-tools/blob/master/docs/renderapp.png?raw=true" width="400">

[tulip]: http://www.chip.de/downloads/Tulip-64-Bit_41528289.html
