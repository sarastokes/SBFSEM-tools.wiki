Welcome to the SBFSEM-tools wiki!
Please note: this is under construction and will soon move to the official [Neitz lab repository](http://github.com/neitzlab/sbfsem-tools).

#### Getting started
Scroll down to read more about the program, or check out some [pictures](Gallery.md) of SBFSEM-tools' capabilities.

Using this program for the first time? Check out the [user interface][UI]. If you're new to Matlab, there's information about setup in the old documentation [documentation](docs/sbfsem_tools_documentation.pdf).
If you want to use SBFSEM-tools to write your own code, read about the [Neuron][neuron] class, then check out the [API][API].

#### About
SBFSEM-tools is a open source MATLAB toolbox developed in the [Neitz Lab][neitz] at the University of Washington. SBFSEM-tools was built around the [Viking][viking] annotation software, however, many aspects are quite general and may apply easily to other programs and imaging methods.
SBFSEM-tools provides Matlab support for accessing the connectome annotation database API. Annotation data through Viking's OData service and parsed into Matlab data types. This is abstracted so users can work with familiar objects (neuron, synapse, etc). SBFSEM-tools provides a framework to support data mining and user-defined analysis as well as user interfaces to avoid programming entirely. 

#### Key features:
- Efficent, accurate 3D rendering of neurons:
  - Volume rendering of Closed Curve annotations
  - Polygon meshes from Disc annotations
  - Segmentation and volume rendering of free-form traces over a stack of EM images. 
- Standard analysis routines for both single neurons and networks.
- Image registration: surfaces from IPL boundary markers, XY offset calculations.
- Support for generating high resolution, publication quality images
- Export 3D models to use in programs like Blender

#### For more information:
- [Viking][viking] software
- [Neitz Lab][neitz] website.
- Contact sarap44@uw.edu

[neuron]: http://github.com/sarastokes/SBFSEM-tools/wiki/Neuron
[UI]: https://github.com/sarastokes/SBFSEM-tools/wiki/User-Interface
[API]: https://github.com/sarastokes/SBFSEM-tools/wiki/API
[neitz]: <http://www.neitzvision.com/>
[viking]: <https://connectomes.utah.edu/>