Welcome to the BlitzenEngine0 wiki!

# **Rendering:**

**GLTF**:
***

When Blitzen Starts it expects command line arguments that will be treated as gltf filepaths (unless they are a special string, like RenderingStressTest). If a gltf scene is found at the filepath, the engine will save the necessary values to the rendering resources.
***


**Rendering Resources**:
***
!Most of what is discussed below is part of blitRenderingResources.h and blitzenRenderingResources.cpp files. You can also see how the resources are treated by the renderer and the shaders in vulkanRendererSetup.cpp and vulkanDraw.cpp source files, and of course in the Vulkan Shaders themselves.

Once the Engine goes through all the command line arguments, it takes the rendering resources and passes them to the active renderer (primarily Vulkan). 


**__Vertices->** Vertices are all dynamically allocated on a single global array held by the RenderingResources struct. Each element's type is **BlitML::Vertex**... which has 3 attributes; The position attributes which is a 3D vector (3 floats), The surface normal attribute which is 4 8bit integers (x, y, z, w), The tangents which are also made up of 4 8bit integers (x, y, z, w), and The uv coordinates which are made up of 2 16 bit integers (treated as half floats in the shaders).
When everything is loaded the renderer can treat them as it wishes, but the primary goal of the design is for all vertices to be passed to a single storage buffer, which will be used with indirect drawing. That's what the **Vulkan Renderer** does, which is the primary API at them moment.

**__Indices->** The rendering resource system assumes that the renderer uses indexed draw calls, and so it loads indices for the vertices of every model. If they don't exist, they are loaded with the help of the MeshOptimizer library. All indices are dynamically allocated on a single array held by the RenderingResources struct. Each element is a 32bit integer. The Primary Renderer saves all indices on a single index buffer and binds it once before the calling each IndirectDraw call.

**Primitives / Surfaces->** Every primitive that is loaded is passed to the **BlitzenEngine::PrimitiveSurface** array held by the RenderingResources struct. The Primitive Surface holds data that is the same for each instance of this surface. Specifically, it holds bounding sphere data (used for frustum culling), an index to the global material buffer to access the surface's material, an array of LOD objects, which in turn holds the indices needed to draw the chosen level of detail for the primitive surface. The primary renderer passes all surfaces to a single storage buffer, to be accessed by each render object that uses them.

****Transforms**->** The transform of each mesh is passed as a **BlitzenEngine::MeshTransform** on the array held by the RenderingResources struct. Each instance of a mesh has a different transform but each mesh can have multiple render objects, so render object and transform are not the same struct. The primary renderer passes the transform data to a single storage buffer, to be accessed by each render object in the shaders.

**RenderObjects->** Render Objects are held a fixed size array. It's expected to be very big in size, so it is held by the RenderingResources struct which is meant to be allocated on the heap. The size is held by a constant expression **(ce_maxRenderObjects)**. Its element count is increment each time a new **BlitzenEngine::RenderObject** is passed. The RenderObject instance holds two indices, one to its primitive, and one to its transform. The Primary Renderer allocates them on a single storage buffer, so that the shaders can access the correct primitive and transform data of each instance.

**WORK IN PROGRESS** 