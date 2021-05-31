# Release 1.3.1

### build system
* Added new function `require_external` for easy import of common externals (defined in `externals/CMakeExternals.cmake`)
* Added support for Ninja generator
* Added project variable `ENABLE_CUDA`
* Renamed `USE_MPI` to `ENABLE_MPI`
* The default installation path was changed to the `install` subdirectory of the build folder (`${CMAKE_BINARY_DIR}/install`)
* static build of all plugins and externals
* plugin system refactored

### tools
* Delete old configurator
* Added a convenience script `utils/GLStateChecker.py` to launch apitrace with megamol to check GL state when entering/leaving debug groups. A convenience define RIG_RENDERCALLS_WITH_DEBUGGROUPS adds debug groups to any Renderer*DModule callbacks.
* `btf-peek` for Visual Studio Code also supports snippets referenced by name only (this requires opening the megamol folder so all files are known)

### CI
* Added continuous integration with gcc-9
* Added continuous integration with clang-10
* Support of ninja generator

--------

### core

* Selection
  * Moved `FlagStorage` and `FlagCall` from infovis plugin to core
  * Changed `FlagStorage` and `FlagCall` interface and mechanism so that only one using module (or the call) ever owns 
the Flag data
  * Added FlagStorage_GL for shorter round-trips in GPU-only modules, updated SPLOM, PCP, GlyphRenderer to use that
* `ArrowRenderer`
  * Added FlagCall support
* Updated Lua to 5.3.5
* Refactored LuaInterpreter based on Patrick's old branch. You can now have many LuaInterpreters! Also, improved registering of functions and constants. Sandboxing might finally be correct even.
* `SphereRenderer`
  * Added ~~FlagCall~~ FlagCallRead_GL support
  * Shader and code consolidation
* `TableToParticles`
  * Considering radius to bbox size calculation
* New camera parameters are exposed in gui
* Fixed assorted camera control weirdness
* There are now two types of orbital camera manipulators: arcball and turntable (fixed up-axis)
* Orbital camera manipulators now offer zooming (left mouse) and panning (middle mouse button)
* Camera input move and angle step are now given in units/degrees per second
* `BoundingBoxRenderer` can render a view cube
* **MMPLD fixes that break compatibility for incorrectly written files with version 1.3**
* No specular highlight in sphere shaders
* Fixed tile setup in View3D_2
* Extended ParamUpdateListeners to communicate updates as a batch per frame
  * Includes changes in ParamSlot and Params to support this new functionality without notification spam
* **Spdlog as log backend**
* New CallRender3D that just uses GL free functionality
* ~~CallRender3DGL now derives from CallRender3D~~
* New View3D that uses CallRender3D (headless)
* Deleted vislibs camera
* More changes that split GL and non-GL code
* RenderUtils calls is now in the core
* New context renderer that ports generic framebuffers to the screen (ContextToGL)
* Deleted RenderOutput
* Deleted deprecated cluster modules
* Simplified call hierarchy

--------
### light source handling
* Different light types split into different structs (instead of single Überstruct)
* New collection class that stores (shared pointers of) lights of various type in a single container and allows easy retrieval of specific light types
* CallLight now derived from versioned generic call and transports new light collection
* AbstractLight updated to robustly handle changes to light chains or withing individual lights
* Renderers (derived by Renderer3DModule_2) now longer contain a light slot by default. Getting light data and updates from the new collection is more straightfoward, making implementation of lights in individual renderer more agreeable.
* (So far, only plugins that are enabled on default + OSPRay are updated.)

--------
### datatools plugin
* Added TableManipulator that executes a lua snippet to transform a table
* Fixed bug in the PlyDataSource that did not allow the user to preset the visualized fields
* Added TableSelectionTx Module, which can send the current selection of a flag storage to an external zmq socket.

--------
### infovis plugin

* `ParallelCoordinatesRenderer2D`
  * discrete rendering fixed
  * picking and brushing fixed
  * time-awareness

-------

### gui plugin

* Using ImGui version 1.82 (docking branch)
* For more details see bug and feature tracker [#539](https://github.com/UniStuttgart-VISUS/megamol/issues/539)
* `GUIWindows`
  * Adapted GUI behaviour like proposed in issue #353
  * Fixed UTF-8 en-/decoding for serialization to lua file and JSON string
  * Added hotkeys of new camera to hotkey duplicates check
  * Added parameter search field 
* `Transfer Function Editor`
  * Added value range for texture
* Replaced `WatermarkRenderer` with more extensive `OverlayRenderer`
  * Provides four different overlay modes (Text, Texture, Parameter Value, Transport Control Icons)
* `Configurator`
  * The new ImGui `Configurator` can be opened as window via GUI menu. See readme of gui plugin for all available features and usage.
* `3D Orbital' parameter widget for quantitative manipulation of rotation:
  * Change direction of vec3 parameter.
  * Change rotation via vec4 parameter which is interpreted as quaternion.
* Enabled ImGui window docking (save,load via GUI state)
* Pickable view cube widget for selection of default camera views.
* GUI settings (scale,visibility,state) via LUA commands
* Allow to switch running graph (choose from loaded projects in configurator)
* Log messages can be pushed to GUI pop-up via string tags.
* GUI windows, popups and notification can easily be registered by frontend services.

--------

### cinematic plugin

* Changed keyframe format to JSON.
* Changed cinematic plugin hotkeys to prevent multiple assignment.
* Export project to header of rendered PNG files.
* ImGui window for cinematic hotkeys

--------

### protein plugin

* Added module able to extract protein cavities when using multiple MSMS meshes (`MSMSCavityLoader`)
* Added loader and calls for [CAVER](https://www.caver.cz/) tunnel data (`CaverTunnelResidueLoader`, `TunnelResidueDataCall`)
* The `PDBLoader` is now able to keep the original atom IDs written in the PDB files
* Added modules and examples necessary to produce visualizations as shown in the "Molecular Sombreros" paper (`TunnelCutter`, `SombreroWarper`, and `SombreroMeshRenderer`)

--------

### protein CUDA plugin

* Now available also on Linux

--------

### volume plugin

* Added module for writing dat-raw files from `VolumetricDataCalls` (`DatRawWriter`)

--------

### configurator - DEPRECATED

* you can now copy lua snippets of selected items ([CTRL]-[Shift]-[c])
* slot names are shown when right-dragging connections
* configurator can now import simple lua project files
* added various shortcuts

--------

### vtk-m plugin

* New plugin for vtk data
* vtkmDataSource (reads vtk data) + vtkmDataRenderer (renders the data)

--------

### moldyn plugin

* Added new box-glyph renderer 
* Added ellipsoid renderer
* Sphere intersection from Raytracing Gems
* Fixed bug in SSBO allocation
* Sphere rendering works on AMD GPUs

--------

### thermodyn plugin

* The BoxRenderer now properly reuses already known data to increase the rendering performance

--------

### OSPRay_plugin

* Added instancing to geometires to apply transformations
* Now supports the OSPRay 2.x API

--------

### astro plugin

* Added the astro plugin that was used to win the SciVis contest 2019

--------

### adios plugin

* adios_plugin now understands attributes, added ls1 particle format
