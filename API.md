Other than a few specialized queries, interaction with the annotation database revolves around the `Neuron` class. Read the high-level methods on [neuron][neuron] page before this one.

## Structure Types
The Viking Structure Types are represented as an enumerated type ('sbfsem.core.VikingStructureTypes') and the Tags are found in the 'synapses' property table of each Neuron. However, for simplicity, while importing synapses, this program combines the Structure Type and Tags into a single enumerated type ('sbfsem.core.StructureTypes') which is used for all subsequent analysis.

So, for example, a ribbon post-synapse and a conventional post-synapse are both VikingStructureType 35. Based on the Tags, these are set to StructureType 'RibbonPost' and 'ConvPost', respectively.

The StructureType class comes with a few helpful methods for parsing through synapses and other structures. Each returns a true/false.
1. *isSynapse* - Whether the structure is a synapse or not (e.g. ConvPost vs Mitochondria).
2. *isPre* - Whether a synapse is pre-synaptic (e.g. RibbonPre).
3. *isPost* - Whether a synapse is post-synaptic (e.g. RibbonPost).
4. *isUndirected* - Returns whether the synapse is undirected (e.g. Desmosome) or directed (e.g. RibbonPre).
5. *isBoundaryMarker* - Whether the structure type is a boundary marker (e.g. IPLGCLBoundary).
6. *StructureColor* - Returns the default RGB for each structure type.


## Neuron Methods
This section is incomplete

1. *checkSynapses* - Ensures synapses have been imported. If not, runs the 'updateSynapses' method. I include this in all the Neuron methods involving synapses.
```matlab
% Syntax: tf = NEURON.checkSynapses();
neuron.checkSynapses();

% Return true/false on whether the synapses are imported
tf = neuron.checkSynapses();
```

2. *synapseNames* - Updates the annotation data by re-importing from the Viking database
```matlab
% Syntax: NEURON.synapseNames(toChar);
% Return synapse names, default return type is StructureType
names = obj.synapseNames();

% Return synapse names as char
names = obj.synapseNames(true);
```

[neuron]: https://github.com/sarastokes/sbfsem-tools/wiki/Neuron
