The Material Layering System is built on four shading nodes. Only the *osl/material/PxrSurface* node is used directly. The other three are "glue" nodes that are contained inside a Katana macro.

# osl/material/PxrSurface
The *osl/material/PxrSurface* node defines a single material based on the [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) bxdf responses and a set of corresponding displacements. It forms a complete material, allowing control over all the connectable (non-constant) surface response parameters and surface displacements.