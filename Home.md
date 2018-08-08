# Introduction
The Production Shading Library at Laika is developed in a [Linux](https://en.wikipedia.org/wiki/Linux) environment. Specifically, [Fedora](https://getfedora.org). This initial release does not contain any facilities for building in other operating system environments. That said, as long as the necessary `c++` compiler and `make` commands are available, it should be relatively simple to build the shading-library code on other platforms.

# Contents
Since the shading-library repository contains only those portions of Laika's Production Shading Library that have been open sourced, each component is documented individually in the following sections.

## [Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System)
The [Material Layering System](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System) encapsulates a &quot;material&quot;, which is the combination of a set of responses to illumination (the set of bxdf's) ***plus*** the surface displacement, into a single shading node. It also allows materials to be layered one over the other simply by connecting one material node to another in a daisy-chain to define their layering order. The materials' displacements and bxdf responses combine intuitively and in a physically realistic way automatically. Adding, removing, or altering a single material layer is trivial and involves handling just a single node in the material layering chain. All interactions with the other layered materials maintain their physically correct combination with the altered node and each other.

# Building Instructions
Coming soon.