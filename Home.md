*Welcome to the SBFSEM-tools wiki!* Please note: this is under construction and will soon move to the official [Neitz lab repository](http://github.com/neitzlab/sbfsem-tools).

#### Getting started
Scroll down to read more about the program, or check out some [pictures][gallery] of SBFSEM-tools' capabilities.

If you want to use SBFSEM-tools to write your own code, read about the [Neuron][neuron] class, then check out tools for working with Viking's [API][API].

If you want to avoid programming entirely, check out the [user interface][UI]. If you're new to Matlab, there's information about setup in the old [documentation][olddocs].

#### About
SBFSEM-tools is a open source MATLAB toolbox developed in the [Neitz Lab][neitz] at the University of Washington. SBFSEM-tools was built around the [Viking][viking] annotation software, however, many aspects are quite general and may apply easily to other programs and imaging methods.

SBFSEM-tools provides Matlab support for accessing the connectome annotation database API. Annotation data is queried through Viking's OData service and parsed into Matlab data types. This is abstracted so users can work with familiar objects like neurons, synapses, etc. SBFSEM-tools provides a framework to support data mining and user-defined analysis. However, the key functionality can be accessed without programming through user interfaces.

Importantly, this program is designed around an interest in open sourcing the data and code used in scientific research. Resources to enable sharing the data and code used in by this program for publications are in place. Check back for examples as we will post the data and code used in our publications to the [NeitzLab Github][neitzgithub].

#### Key features:
- Efficent, accurate 3D rendering of neurons:
  - Volume rendering of Closed Curve annotations
  - Polygon meshes from Disc annotations
  - Segmentation and volume rendering of free-form traces over a stack of EM images.
- Standard analysis routines for both single neurons and networks.
- Image registration: surfaces from IPL boundary markers, XY offset calculations.
- Support for generating high resolution, publication quality images
- Export 3D models to use in programs like Blender, NEURON and ParaView.


#### Work in progress:
- A more intuitive representation of connectivity networks. For now, this program is best for analyses and visualization of single neurons. See the tools for network analysis developed by Jamie Anderson in the Jones lab: [py-connectome-analysis][jamiepythonrepo], [TulipPaths][tuliprepo].
- A more generalized framework for OData queries (in the meantime, contact me if you would like a [Postman][postman] collection explaining common queries).

#### For more information:
- [Viking][viking] software
- [Neitz Lab][neitz] website.
- Contact sarap44@uw.edu

[neuron]: http://github.com/sarastokes/SBFSEM-tools/wiki/Neuron
[UI]: https://github.com/sarastokes/SBFSEM-tools/wiki/User-Interface
[API]: https://github.com/sarastokes/SBFSEM-tools/wiki/API
[gallery]: https://github.com/sarastokes/SBFSEM-tools/wiki/Gallery
[neitz]: <http://www.neitzvision.com/>
[viking]: <https://connectomes.utah.edu/>
[jamiepythonrepo]: <https://github.com/jamesra/py-connectome-analysis>
[tuliprepo]: <https://github.com/jamesra/TulipPaths>
[olddocs]: <https://github.com/sarastokes/SBFSEM-tools/blob/master/docs/sbfsem_tools_documentation.pdf>
[neitzgithub]: <https://github.com/neitzlab>