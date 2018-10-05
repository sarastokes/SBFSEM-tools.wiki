
## Structure Types
The Viking Structure Types are represented as an enumerated type ([`sbfsem.core.VikingStructureTypes`][vikingstructuretypes]) and the Tags are found in the `synapses` property table of each Neuron. However, for simplicity, while importing synapses, this program combines the Structure Type and Tags into a single enumerated type ([`sbfsem.core.StructureTypes`][mystructuretypes]) which is used for all subsequent analysis.

So, for example, a ribbon post-synapse and a conventional post-synapse are both VikingStructureType 35, `PostSynapse`. Based on the Tags, these are set to StructureType `RibbonPost` and `ConvPost`, respectively.

The StructureType class comes with a few helpful methods for parsing through synapses and other structures. Each returns a true/false.
1. *isSynapse* - Whether the structure is a synapse or not (e.g. ConvPost vs Mitochondria).
2. *isPre* - Whether a synapse is pre-synaptic (e.g. RibbonPre).
3. *isPost* - Whether a synapse is post-synaptic (e.g. RibbonPost).
4. *isUndirected* - Returns whether the synapse is undirected (e.g. Desmosome) or directed (e.g. RibbonPre).
5. *isBoundaryMarker* - Whether the structure type is a boundary marker (e.g. IPLGCLBoundary).
6. *StructureColor* - Returns the default RGB color for each structure type.


## Neuron
Most interaction with the annotation database revolves around the `Neuron` class. Read the high-level methods on [neuron][neuron] page before this one.

1. **checkSynapses** - Ensures synapses have been imported. If not, runs the 'updateSynapses' method. I include this in all the Neuron methods involving synapses.
```matlab
% Syntax: tf = NEURON.checkSynapses();
neuron.checkSynapses();

% Return true/false on whether the synapses are imported
tf = neuron.checkSynapses();
```

2. **synapseNames** - Updates the annotation data by re-importing from the Viking database
```matlab
% Syntax: NEURON.synapseNames(toChar);
% Return synapse names, default return type is StructureType
names = obj.synapseNames();

% Return synapse names as char
names = obj.synapseNames(true);
```

3. **getCellNodes** - The `nodes` property table contains both synapse and cell body nodes. This function returns a table with only the cell body rows.
```matlab
T = obj.getCellNodes();
```

4. **getSynapseNodes** - Same idea as `getCellNodes` but returns a table with only the synapse rows
```matlab
T = obj.getCellNodes();
```

5. **getSomaXYZ** - Returns the XYZ coordinates of the single largest annotation.  If multiple annotations are the same maximum size, returns the median.
```matlab
xyz = obj.getSomaXYZ();
```

6. **getCellXYZ** - Returns the XYZ coordinates (in microns), for each cell body node as an Nx3 matrix.
```matlab
xyz = obj.getCellXYZ();
```

7. **getSynapseXYZ** - Returns the XYZ coordinates (in microns), for each node of a specific synapse name (input can be char or sbfsem.core.StructureTypes). If you forget the synapse names, `NEURON.printSyn()` provides a quick reminder of the names of all the synapses in the cell.
```matlab
% Syntax: xyz = NEURON.getSynapseXYZ(synapseName)

% Return pre-synaptic ribbons
xyz = obj.getSynapseXYZ('RibbonPre')

% Return desmosomes. Input isn't case sensitive
xyz = obj.getSynapseXYZ('desmosome')

% Return conventional pre-synapses. Input can also be sbfsem.core.StructureTypes.
xyz = obj.getSynapseXYZ(sbfsem.core.StructureTypes.ConvPre);
```

8. **getSomaID** - Returns the ID of the largest annotation. If multiple annotations are the same maximum size, returns the median.
```matlab
somaID = obj.getSomaID();
```

9. **getSynapseIDs** - Returns location IDs for a specific synapse name (input can be char or sbfsem.core.StructureTypes). If you forget the synapse names, `NEURON.printSyn()` provides a quick reminder of the names of all the synapses in the cell.
```matlab
locationIDs = obj.getSynapseIDs('GABAPre');
```

10. **graph** - Returns representation of Neuron as a [graph][matlabgraph]
```matlab
% Syntax: G = obj.graph('directed', false, 'synapses', false, 'visualize', false)

% Create an undirected graph including only the cell body nodes
G = obj.graph();

% Create a directed graph (digraph) with only cell body nodes and plot
G = obj.graph('directed', true, 'visualize', true);
```


## Boundary Markers
The `sbfsem.builtin.INLBoundary` and `sbfsem.builtin.GCLBoundary` classes represent all the individual INL-IPL and GCL-IPL markers in a volume. The individual markers are fit to a surface describing the local variations in IPL depth. See the [tutorial][markertutorial] on Boundary Markers for a helpful overview.


[neuron]: https://github.com/sarastokes/sbfsem-tools/wiki/Neuron
[vikingstructuretypes]: https://github.com/sarastokes/SBFSEM-tools/blob/master/%2Bsbfsem/%2Bcore/VikingStructureTypes.m
[mystructuretypes]: https://github.com/sarastokes/SBFSEM-tools/blob/master/%2Bsbfsem/%2Bcore/StructureTypes.m
[matlabgraph]: https://www.mathworks.com/help/matlab/graph-and-network-algorithms.html
[markertutorial]: https://github.com/sarastokes/sbfsem-tools/blob/master/tutorials/tutorial_BoundaryMarkers.m