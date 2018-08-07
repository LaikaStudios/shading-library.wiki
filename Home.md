# Introduction
The Production Shading Library at Laika is developed in a [Linux](https://en.wikipedia.org/wiki/Linux) environment. Specifically, [Fedora](https://getfedora.org). This initial release does not contain any facilities for building in other operating system environments. That said, as long as the necessary `c++` compiler and `make` commands are available, it should be relatively simple to build the shading-library code on other platforms.

# Contents
Since the shading-library repository contains only those portions of Laika's Production Shading Library that have been open sourced, each component is documented individually in the following sections.

## [Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System)
The term "material" is somewhat overloaded. One use refers to a relatively thin layer of a single substance with its own individual bxdf response characteristics, as in [A Comprehensive Framework for Rendering Layered Materials](http://www.cs.cornell.edu/projects/layered-sg14/) (http://www.cs.cornell.edu/projects/layered-sg14/layered.pdf).

I use the word "stratum" to refer to such an individual bxdf response layer, and the word "material" for the aggregate of such layered strata. In this way, a surface shader such as [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface), which contains a number of individual bxdf responses, defines the response characteristics of a single material.

Now that our terms are clear, let's move on.

First, the [Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System) encapsulates a &quot;material&quot;, which is the combination of a set of responses to illumination (the set of bxdf's) ***plus*** the surface displacement, into a single shading node. Secondly, it allows materials to be layered one over the other simply by connecting one material node to another in a daisy-chain to define their layering order. Lastly, the materials' displacements and bxdf responses combine intuitively and in a physically realistic way automatically. Adding, removing, or altering a single material layer is trivial and involves handling just a single node in the material layering chain. All interactions with the other layered materials maintain their physically correct combination with the altered node and each other.

Other layering systems use separate shading graphs for the bxdf and displacement portions, which makes using them extremely cumbersome and non-intuitive, and their layering is based on low-level mixing nodes that require the shading network author to manually construct all aspects of their combination. This results in very complicated shading graphs which are extremely difficult to navigate and modify, as there is no way to cleanly define a single material separate from its combination with the rest of the materials in the overall bxdf and displacement networks.