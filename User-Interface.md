## RenderApp
The main user interface is `RenderApp.m`. This is designed to be as straight-forward as possible for people without MATLAB experience.

```matlab
RenderApp();
```
Choose which volume you would like to use. You can't switch volumes inside RenderApp, but you can have multiple open simultaneously.

## Synapse Analysis UIs
There are several other UIs designed for analyzing synapse distributions. These can be reached from inside RenderApp, by right clicking on a neuron in the left checkbox panel, then choosing from one of the Views. 

### GraphApp
The end goal for GraphApp is to be a viable alternative to exporting neurons into Tulip. It still needs some work, but performs better than it's predecessor, NodeView.

### SomaDistanceView

### StratificationView
