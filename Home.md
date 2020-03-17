Since the shading-library repository contains only those portions of Laika's Production Shading Library that have been open sourced, each component, along with any specific revisions, is documented individually in the following sections.

# Material Layering System

The term "material" is somewhat overloaded. One use refers to a relatively thin layer of a single substance with its own individual bxdf response characteristics, as in [A Comprehensive Framework for Rendering Layered Materials](http://www.cs.cornell.edu/projects/layered-sg14/) (http://www.cs.cornell.edu/projects/layered-sg14/layered.pdf).

I use the word "stratum" to refer to such an individual bxdf response layer, and the word "material" for the aggregate of such layered strata. In this way, a surface shader such as [PxrSurface](https://rmanwiki.pixar.com/display/REN23/PxrSurface), which contains a number of individual bxdf responses (i.e. strata), defines the response characteristics of a single *material.*

The Material Layering System consists of two parts. First, it encapsulates a material, which is the combination of a set of responses to illumination (the set of bxdf's) ***plus*** the surface displacement, into a single shading node.
Second, it allows material nodes to be layered one over the other
using a simple mechanism to define their layering order and masking behavior.
Adding, removing, or altering a single material layer is trivial and involves handling just a single node in the shading graph.
All interactions with the other layered materials maintain their physically correct combination with the altered node and each other.

![](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/v2/Teapot.katana.jpg)

Other layering systems use separate shading graphs for the bxdf and displacement portions, which makes using them extremely cumbersome and non-intuitive, and their layering is based on low-level mixing nodes that require the shading network author to manually construct all aspects of their combination.
This results in very complicated shading graphs which are extremely difficult to navigate and modify, as there is no way to cleanly define a single material separate from its combination with the rest of the materials in the overall bxdf and displacement networks.

## Current Versions
These are the current Material Layering System versions.

### [v1 Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/v1_Material-Layering-System)

This is the initial version built using RenderMan 22 and Katana 3.0.

### [v2 Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/v2_Material-Layering-System)

This is the latest development version built using RenderMan 23 and Katana 3.2+.
