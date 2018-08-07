The Material Layering System is built on four custom [RenderMan](https://renderman.pixar.com/product) shader nodes and a katana macro. Only the [osl/material/PxrSurface](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System/#oslmaterialpxrsurface) shader node and the [PxrSurface_Controls](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System/#PxrSurface_Controls) katana macro are used directly. The other three shaders are "glue" nodes that are contained inside the [PxrSurface_Controls](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System/#PxrSurface_Controls) katana macro.

# osl/material/PxrSurface
The *osl/material/PxrSurface* shader node defines a single material based on the [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) bxdf responses plus a set of corresponding displacements. It forms a complete, individual material, allowing control over all the connectable (non-constant) surface response parameters and surface displacements. It is this node that is daisy-chained with other *osl/material/PxrSurface* nodes to define a multi-layered material.

# PxrSurface_Controls
The *PxrSurface_Controls* node is a katana macro that is placed at the end of a material layering chain and produces the **prmanBrdf** and **prmanDisplacement** outputs that are then connected to a katana **NetworkMaterial** or similar node type. It also provides the user interface to all the non-connectable (constant) [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) controls. Internally, it contains the other "glue" shader nodes that produce the Material Layering functionality. 

## Glue Shader Nodes
These shaders are used inside the [PxrSurface_Controls](https://github.com/LaikaStudios/shading-library/wiki/Material-Layering-System/#PxrSurface_Controls) katana macro. They are not exposed to the end user.

### osl/material/PxrSurfaceAdapter
The *osl/material/PxrSurfaceAdapter's* purpose is to translate the output of last *osl/material/PxrSurface* shader in a Material Layering chain to the parameters of a [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) shader, and to output other values used for controlling displacement.

### ris/data/GetPN
*ris/data/GetPN* produces the surface's original, undisplaced **Po** and **No** values. These are used by the Material Layering System to generate the final displaced surface **P** and shading normal values.

### ris/displace/SetP
*ris/displace/SetP* is used to set the displaced surface's **P** value based on the layered set of materials and their combined displacements.