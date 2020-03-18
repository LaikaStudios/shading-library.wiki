The Material Layering System is based on the [PxrSurface](https://rmanwiki.pixar.com/display/REN23/PxrSurface) shader. This shader contains a number of individual responses and response types that can be used to define a material's response to illumination. A single instance of this shader is used to create the appearance for an entire set of layered materials. To do this, the parameter settings of each material layer are composited together to produce the final set of parameter values that control the PxrSurface shader. Similarly, a single displacement shader is used to create the composited set of layered material displacements.

These two shaders, and the top-level Material Parameters, are contained in the shading-library [katana/Macros/Material_v2_NMC.macro](https://github.com/LaikaStudios/shading-library/tree/dev/katana/Macros). This macro uses the [NetworkMaterialCreate](https://learn.foundry.com/katana/Content/ug/adding_assigning_materials/using_networkmaterialcreate.html) and [ShadingGroup](https://learn.foundry.com/katana/Content/ug/adding_assigning_materials/using_the_shadinggroup_node.html) nodes available in [Katana](https://www.foundry.com/products/katana) version 3.2 and higher to encapsulate all the shading required to define a fully Layered Material that will be rendered with [RenderMan 23](https://rmanwiki.pixar.com/display/REN23/RenderMan+23+Documentation) and [RenderMan 23 for Katana](https://rmanwiki.pixar.com/display/RFK23/RenderMan+23+for+Katana).

# Material_v2_NMC

![](https://github.com/LaikaStudios/shading-library/blob/dev/wiki_images/Material_v2_NMC.macro.jpg)

![](https://github.com/LaikaStudios/shading-library/blob/dev/wiki_images/Material_v2_NMC.macro.png)

The **Material_v2_NMC** Parameters set the constant, non-connectable attributes that control the PxrSurface shading computations. Since these are constants of the PxrSurface shader, these settings will apply to all the Material Layers it contains.

![](https://github.com/LaikaStudios/shading-library/blob/dev/wiki_images/Material_v2_NMC.params.png)

# Material_v2_Shaders

Inside the Material_v2_NMC node is a **Material_v2_Shaders** ShadingGroup node.