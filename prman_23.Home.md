# Contents

Since the shading-library repository contains only those portions of Laika's Production Shading Library that have been open sourced, each component is described individually in the following sections.

- [Material Layering System](#material-layering-system)
- [Annotate displayfilter](#annotate-displayfilter)

# [Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/prman_23.Material-Layering-System)

The term "material" is somewhat overloaded.
One use refers to a relatively thin layer of a single substance with its own individual bxdf response characteristics,
as in [A Comprehensive Framework for Rendering Layered Materials](http://www.cs.cornell.edu/projects/layered-sg14/) (http://www.cs.cornell.edu/projects/layered-sg14/layered.pdf).

I use the word "stratum" to refer to such an individual bxdf response layer, and the word "material" for the aggregate of such layered strata.
In this way, a surface shader such as [PxrSurface](https://rmanwiki.pixar.com/display/REN23/PxrSurface),
which contains a number of individual bxdf responses (i.e. strata), defines the response characteristics of a single *material.*

The [Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/prman_23.Material-Layering-System) consists of two parts.
First, it encapsulates a material, which is the combination of a set of responses to illumination (the set of bxdf's)
***plus*** the surface displacement, into a single shading node.
Second, it allows any number of material nodes to be layered one over the other
using a simple daisy-chain mechanism to define their layering order and masking behavior.
Adding, removing, or altering a single material layer is trivial and involves handling just a single node in the shading graph.
All interactions with the other layered materials maintain their physically correct combination with the altered node and each other.

![](https://github.com/LaikaStudios/shading-library/blob/prman_23/wiki_images/Teapot.katana.jpg)

Other layering systems use separate shading graphs for the bxdf and displacement portions,
which makes using them extremely cumbersome and non-intuitive,
and their layering is based on low-level mixing nodes that require the shading network author to manually construct all aspects of their combination.
This results in very complicated shading graphs which are extremely difficult to navigate and modify,
as there is no way to cleanly define a single material separate from its combination with the rest of the materials
in the overall bxdf and displacement networks.

# [Annotate displayfilter](https://github.com/LaikaStudios/shading-library/wiki/prman_23.Annotate)

The [Annotate displayfiter](https://github.com/LaikaStudios/shading-library/wiki/prman_23.Annotate) provides a fairly simple bit of functionality:
annotate a rendered image.
This [RenderMan displayfilter](https://rmanwiki.pixar.com/display/REN23/Sample+and+Display+Filters) uses the
[FreeType](https://www.freetype.org) library to determine the font used.

![](https://github.com/LaikaStudios/shading-library/blob/prman_23/wiki_images/Annotate.png)

In this example, multiple displayfilters are combined using the
[PxrDisplayFilterCombiner node in Katana](https://rmanwiki.pixar.com/pages/viewpage.action?pageId=56496700).