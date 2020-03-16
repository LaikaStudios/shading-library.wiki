# Contents
Since the shading-library repository contains only those portions of Laika's Production Shading Library that have been open sourced, each component, along with any specific revisions, is documented individually in the following sections.

## Material Definition

The term "material" is somewhat overloaded. One use refers to a relatively thin layer of a single substance with its own individual bxdf response characteristics, as in [A Comprehensive Framework for Rendering Layered Materials](http://www.cs.cornell.edu/projects/layered-sg14/) (http://www.cs.cornell.edu/projects/layered-sg14/layered.pdf).

I use the word "stratum" to refer to such an individual bxdf response layer, and the word "material" for the aggregate of such layered strata. In this way, a surface shader such as [PxrSurface](https://rmanwiki.pixar.com/display/REN23/PxrSurface), which contains a number of individual bxdf responses (i.e. strata), defines the response characteristics of a single *material.*

Now that our terms are clear, here are the current versions of the Material Layering System.


## [v1 Material Layering System](https://github.com.LaikaStudios/shading-library/wiki/v1_Material-Layering-System)

This is the initial version built using RenderMan 22 and Katana 3.0.

## [v2 Material Layering System](https://github.com.LaikaStudios/shading-library/wiki/v2_Material-Layering-System)

This is the latest development version built using RenderMan 23 and Katana 3.2+.
