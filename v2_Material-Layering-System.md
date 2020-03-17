# v2 Material Layering System

## Building Instructions
The Production Shading Library at Laika is developed in a [Linux](https://en.wikipedia.org/wiki/Linux) environment. Specifically, [Fedora](https://getfedora.org). This initial release does not contain any facilities for building in other operating system environments. That said, as long as the necessary `c++` compatible compiler and `make` and `rsync` commands are available, it should be trivial to build the shading-library code on other platforms.

To build the contents, execute

    make clean; make

in your local checkout directory of the shading-library. This will put the built contents in a `build` sub-directory.

## Katana Environment
Assuming you checked out this git repository to `~/shading-library` and have built it, katana's execution environment should have the following environment variables set. Make any alterations necessary for your specific set of software.

Using `bash` shell:

    # Shading-library installation location.
    export SHADING_LIBRARY="${HOME}/shading-library"

    # Pixar installation location.
    export PIXAR_ROOT="/opt/pixar"

    # RenderMan version.
    export RMAN_MAJOR="23"
    export RMAN_MINOR="2"
    export RMAN_MICRO=""
    export RMAN_VERSION="${RMAN_MAJOR}.${RMAN_MINOR}${RMAN_MICRO}"

    # Katana version.
    export KATANA_MAJOR="3"
    export KATANA_MINOR="2"
    export KATANA_MICRO="v4"
    export KATANA_SHORT_VERSION="${KATANA_MAJOR}.${KATANA_MINOR}"

    # RenderMan and shading-library software locations.
    export RMANTREE="${PIXAR_ROOT}/RenderManProServer-${RMAN_VERSION}"
    export RFK_LOCATION="${PIXAR_ROOT}/RenderManForKatana-${RMAN_VERSION}-katana${KATANA_SHORT_VERSION}"
    export RMAN_RIXPLUGINPATH="${SHADING_LIBRARY}/build:${RMANTREE}/lib/plugins"
    export RMAN_SHADERPATH="${SHADING_LIBRARY}/build:${RMANTREE}/lib/plugins:${RMANTREE}/lib/shaders"

    # Katana resource locations.
    export KATANA_RESOURCES="${RFK_LOCATION}/plugins/Resources/PRMan${RMAN_MAJOR}:${SHADING_LIBRARY}/katana"


# Implementation
The Material Layering System is built on four custom [RenderMan](https://renderman.pixar.com/product) shader nodes and a [Katana](https://www.foundry.com/products/katana) macro.
Only the [osl/material/PxrSurface](https://github.com/LaikaStudios/shading-library/wiki/v2_Material-Layering-System/#oslmaterialpxrsurface) shader node and the [PxrSurface_Controls](https://github.com/LaikaStudios/shading-library/wiki/v2_Material-Layering-System/#pxrsurface_controls) macro are used directly.
The other three shaders are "glue" nodes that are contained inside the [PxrSurface_Controls](https://github.com/LaikaStudios/shading-library/wiki/v2_Material-Layering-System/#pxrsurface_controls) macro.

## osl/material/v1_PxrSurface
The [osl/material/v1_PxrSurface](https://github.com/LaikaStudios/shading-library/wiki/v1_Material-Layering-System/#oslmaterialpxrsurface-1) shader node defines a single material based on the [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) bxdf responses plus a set of corresponding displacements.
It forms a complete, individual material, allowing control over all the connectable (non-constant) surface response parameters and surface displacements.
It is this node that is layered with other *osl/material/v1_PxrSurface* nodes to define a multi-layered material.

## Material_v1_PxrSurfaceControls & Material_v1_PxrSurfaceMulti
The [Material_v1_PxrSurface](https://github.com/LaikaStudios/shading-library/wiki/v1_Material-Layering-System/#pxrsurface_controls-1) nodes are [Katana](https://www.foundry.com/products/katana) macros that produce the **prmanBxdf** and **prmanDisplacement** outputs that are then connected to a Katana **NetworkMaterial** or similar node type.
They also provide the user interface to all the non-connectable (constant) [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) controls. Internally, they contain the other "glue" shader nodes that produce the Material Layering functionality. 

### Glue Shader Nodes
These shaders are used inside the [Material_v1_PxrSurface](https://github.com/LaikaStudios/shading-library/wiki/v1_Material-Layering-System/#pxrsurface_controls) macros. They are not exposed to the end user.

#### osl/material/v1_PxrSurfaceAdapter
The *osl/material/v1_PxrSurfaceAdapter's* purpose is to translate the output of the last *osl/material/v1_PxrSurface* shader in a Material Layering chain to the parameters of a [PxrSurface](https://rmanwiki.pixar.com/display/REN22/PxrSurface) shader, and to output other values used for controlling displacement.

#### osl/material/v1_PxrSurfaceCompositor
The *osl/material/v1_PxrSurfaceCompositor's* purpose is to composite two *osl/material/v1_PxrSurface* shaders together.

#### osl/utility/DoubleSocket
This is used to connect two Socket outputs together.

#### ris/data/GetPN
*ris/data/GetPN* produces the surface's original, undisplaced **Po** and **No** values. These are used by the Material Layering System to generate the final displaced surface **P** and shading normal values.

#### ris/displace/SetP
*ris/displace/SetP* is used to set the displaced surface's **P** value based on the layered set of materials and their combined displacements.

# User Interface

## osl/material/v1_PxrSurface
The *osl/material/v1_PxrSurface* shader node contains parameters for defining a layerable material. The bxdf parameters are based on the PxrSurface shader. The displacement parameters allow for float and vector displacements. There are also parameters for controlling how the material is combined with other material layers.

In the following parameter lists, the *osl/material/v1_PxrSurface* shader is referenced in the **nodeType** parameter of a **PrmanShadingNode**, and the node's **name** is *material_v1_PxrSurface*.

| Material, Pattern Ramp, Displacement, and Global Parameters | Clear Coat, Primary, and Secondary Specular Parameters |
| :---------------------------------------------------------: | :----------------------------------------------------: |
| ![materialPxrSurface00.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/materialPxrSurface00.png) | ![materialPxrSurfaceClearPrimarySecondary.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/materialPxrSurfaceClearPrimarySecondary.png) |

| Iridescence, Fuzz, Diffuse, and Scatter Parameters | Subsurface, Glass, and Glow Parameters |
| :------------------------------------------------: | :------------------------------------: |
| ![materialPxrSurfaceIriFuzzDiffScatter.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/materialPxrSurfaceIriFuzzDiffScatter.png) | ![materialPxrSurfaceSubGlassGlow.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/materialPxrSurfaceSubGlassGlow.png) |

| Displacement Float Parameters | Displacement Vector Parameters |
| :---------------------------: | :----------------------------: |
| ![materialPxrSurfaceDispFloat.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/materialPxrSurfaceDispFloat.png) | ![materialPxrSurfaceDispVector.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/materialPxrSurfaceDispVector.png) |


## Material_v1_PxrSurface Macros

The *Material_v1_PxrSurfaceControls* and *Material_v1_PxrSurfaceMulti* macros have one or more **Material** inputs, a **Presence** and a utility **Socket** input, and produce a **prmanBxdf** and **prmanDisplacement** output. They contain all the constant (non-connectable) settings used by all the connected material layers. For example, if you select the *Artistic* mode in **Primary_Specular**, all Primary Specular responses in all the connected materials will use the *Artistic* mode. This limitation is due to the way RIS bxdf shaders work: only the variable (connectable) parameters can change from one material layer to another.

![PxrSurfaceControlsNetwork.jpg](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/PxrSurfaceControlsNetwork.jpg)

| PxrSurface_Controls Parameters |
| :----------------------------: |
| ![PxrSurface_Controls_v0.png](https://github.com/LaikaStudios/shading-library/blob/master/wiki_images/PxrSurface_Controls_v0.png) |
