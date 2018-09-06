
## JSON
OData queries reflect the annotation database "as is" and may not correspond to the data used to generate figures for a publication. To avoid issues with backwards compatibility, the data contained in a `Neuron` object can be exported as a JSON file ([example][c943]) and re-imported as a `NeuronJSON` object. `Neuron` and `NeuronJSON` objects can be used interchangeably. The basic framework for creating a permanent record of a `Neuron` object using `sbfsem.io.JSON` is as follows:

```matlab
% Load in two Neuron objects from OData queries
c943 = Neuron(943, 'i');
% Instantiate the JSON object with the volume name/abbreviation and file path for saving JSON files
x = sbfsem.io.JSON('i', 'C:\...\FolderNameToSaveJSON');
% Export the data corresponding to each Neuron
x.export(c943);
% Load by providing the file name as an input to NeuronJSON
c943a = NeuronJSON('C:\...\FolderNameToSaveJSON\i943.json')
```

## SWC
You can also export the Neuron as a `.swc` file using `sbfsem.io.SWC`. This method is not robust and requires some effort (mostly fixing unlinked annotations, so the entire cell structure is connected). However, it's worth the effort as `.swc` files allow the use of a wide range of open source tools. Noteable examples are the NEURON, the TREES toolbox and rendering with swc2vtk. A `NeuronSWC` class for loading back in SWC files is still under construction.
```matlab
% Load a Neuron
c943 = Neuron(943, 'i');
% Instantiate the SWC class
x = sbfsem.io.SWC(c943);
% Try to compile an SWC table
x.go();
% Pay attention to the messages printed to the command line during go()
% Fix these issues, then write the .swc file. 
x.save('C:\...\FolderNameToSaveSWCFile');
```


## Examples
Check back for data/code on two recently submitted papers. Upon acceptance, the data and code used to generate the figures in these papers will be uploaded to the [Neitz Lab github][neitzgithub].

- Patterson, S.S., Kuchenbecker, J.A., Anderson, J.R., Doebley, A., Bordt, A.S., Marshak, D.W., Neitz, M., Manookin, M.B., Neitz, J. (submitted) Black and white sensations are mediated by color opponent neurons.
- Bordt, A.S., Perez, D., Tseng, L., Liu, W.S., Neitz, J., Patterson, S.S., Famiglietti, E.V., Marshak, D.W. (submitted) Synaptic inputs and connectivity of a sparsely branched ganglion cell in the rabbit retina.


[neitzgithub]: https://github.com/neitzlab
[c943]: https://github.com/sarastokes/SBFSEM-tools/blob/master/test/testdata/i943.json