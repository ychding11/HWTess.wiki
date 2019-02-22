Welcome to the HWTess wiki!

## UE4 Learning (This will be removed late)

<!--
# Integration of different Graphic API in UE4
## Threading in Rendering
- Some Graphic Resources are created in Main Thread, but other resources in Rendering Thread.
- Threading Related definitions located at [Engine\Source\Runtime\RenderCore\Public\RenderingThread.h]
- Class [FRHICommandListExecutor ](Engine\Source\Runtime\RHI\Public\RHICommandList.h)
  - It defines how to execute RHI Command list.
  - What is the actual structure of a Command list ?
- Global Variable [FRHICommandListExecutor GRHICommandList](Engine\Source\Runtime\RHI\Private\RHICommandList.cpp)
  - It gives a global reference When a command list flush itself. 

## How different APIs are integrated ?
- Common Definitions in UE4 [Engine\Source\Runtime\RHI\Public\RHIDefinitions.h](), For example
  - ERasterizerCullMode ERasterizerFillMode
  - MaxSimultaneousRenderTargets MaxVertexElementCount MaxSimultaneousUAVs
  - EUniformBufferUsage EPrimitiveType
  - Those types are available to all Dynamic RHI.
- [FDynamicRHI* GDynamicRHI, Engine\Source\Runtime\RHI\Private\DynamicRHI.cpp]()
  - This global pointer is polymorphic.
  - It is used to implement dynamic binding to correct Graphic API.
  - See How GDynamicRHI init [RHIInit() Engine\Source\Runtime\RHI\Private\DynamicRHI.cpp]().
- Abstract [class FDynamicRHI, Engine\Source\Runtime\RHI\Public\DynamicRHI.h]()
  - It is Used globally to abstract different Graphic API, such as Metal, D3D11, D3D12, Vulkan.
  - The interfaces is mainly about all kinds of GPU resources creation, management and update.
- [class FMetalDynamicRHI : public FDynamicRHI, Engine\Source\Runtime\Apple\MetalRHI\Public\MetalRHI.h]() 
  - For example, In order to integrate into UE4, Metal must implements the Abstract Class. 

- [class IDynamicRHIModule : public IModuleInterface Engine\Source\Runtime\RHI\Public\DynamicRHI.h]()
  - Dynamic RHI Module must implement interface IDynamicRHIModule
  - Dynamic RHI refers to Metal, D3D12, D3D11, OpenGL, Vulkan.
  - Each Graphic API has its own way to init Dynamic RHI. That is to implement its own **PlatformCreateDynamicRHI()**.
  - For example, Apple  [PlatformCreateDynamicRHI() Engine\Source\Runtime\RHI\Private\Apple\AppleDynamicRHI.cpp]()

## How Resources are created in Metal ?
- The implementation is a **mix of Objective-C && C++**. 
  - [mtlpp  C++ wrapper around Metal](https://github.com/naleksiev/mtlpp)
- File [Engine\Source\Runtime\Apple\MetalRHI\Public\MetalResources.h]()
  - Metal defines all kinds of GPU Resources in it, such as **FMetalRHIBuffer**, **FMetalTexture**, **FMetalHullShader**.

### Buffer Resource
- The relationship between FMetalRHIBuffer and FMetalBuffer ?
- Buffers are cached Resources.
- [FMetalPooledBufferArgs Engine\Source\Runtime\Apple\MetalRHI\Private\MetalBuffer.h]() defines parameters to create MTLBuffer From Metal.
- [FMetalBuffer FMetalTexture]() are Metal Resource wrapper to MTLBuffer and MTLTexture.
- [FMetalCommandQueue Engine\Source\Runtime\Apple\MetalRHI\Private\MetalCommandQueue.h]() 
  - It is not just a simple wrapper to MTLCommandQueue. It defines immediate and deferred submission mode.
  - It provides feature level check method.
  - It also APIs to do compatiblity between different Metal version.
- MetalRHI maintains an MetalDeviceContext which is responsible for creation of cached Resources such a Buffer.
  - [FMetalContext Engine\Source\Runtime\Apple\MetalRHI\Private\MetalContext.h]()
    - It maintains information of Device Resources and act as an resource service provider.
  - [FMetalDeviceContext : public FMetalContext]() for Resources creation and release by [FMetalResourceHeap 
 Engine\Source\Runtime\Apple\MetalRHI\Private\MetalBuffer.h]().
### Shader Resource
- [class TMetalBaseShader Engine\Source\Runtime\Apple\MetalRHI\Public\MetalResources.h]()
  - TMetalBaseShader is the base class for all other kinds of shader in Metal, it is templated.
- For example, Vertex Shader in Metal implementation has two APIs to create Shader Object.
  - Create [FMetalVertexShader]() Object from source code or byte code.
  - Create [FMetalVertexShader]() Object from FRHIShaderLibrary Object.
  - Those APIs create [FMetalVertexShader]() Object to Represent Vertex Shader in Metal. Then the newly created object is 
 converted to FVertexShaderRHIRef which is the type used by RHI.
    - [FVertexShaderRHIRef]() is a **reference count based** smart pointer type, implemented by template.
- Compiled Shaders are cached and managed to improve performance.
  - Class [FMetalCompiledShaderKey]()<sup>Engine\Source\Runtime\Apple\MetalRHI\Private\MetalShaders.cpp</sup>  It defines Hash Key of compiled Function in Metal Shading Language.
  - Function [HashCombine(), GetTypeHash() ]()<sup>Engine\Source\Runtime\Core\Public\Templates\TypeHash.h</sup> They construct Hash functions in UE4.
  - Class [FMetalCompiledShaderCache Engine\Source\Runtime\Apple\MetalRHI\Private\MetalShaders.cpp ]()
    - This class defines the cache organization. It is a two-level cache, [hash key, function]  [function, library]. 
    - The Cache is implemented as a singleton. 

- File [\Engine\Source\Runtime\Windows\D3D11RHI\Private\D3D11Shaders.cpp]()
  - It includes all code about D3D11 shader object creation.
  - For example Vertex shader, Domain Shader, Hull Shader, Geometry Shader, Compute Shader and Pixel shader. 
  - These are used by class [FD3D11DynamicRHI]().
  - I suppose every RHI shall have such a file to adapt to raw API.
-->

### Add a GlobalShader into UE4 and use console variable to Control
- File to edit [Engine\Source\Runtime\Renderer\Private\DeferredShadingRenderer.cpp]()
- [Reference for UE4.20](http://rcaloca.blogspot.com/2018/01/adding-global-shaders-to-ue4-v20.html)
- I want to know the following things about shader in UE4
  - How is Shader compiled ? Bytecode keep in memory ?
  - How is Shader Object created in case of different graphic lib such as D3D11, OGL? 
  - How are those Shaders combined to form a complete pipe ?
  - Is there any special constraints on writing shader file ?
### temp
- unwrap a mesh
### Custom Shader Node in UE4 
- *CustomExpression0()* function in shader code is paired with custom node in Material Editor.
  - write your own code for function *CustomExpression0*.
  - return type, parameter can be controlled by UI, function name is in a fixed pattern.
  - Maybe useful for PP Material.
  - Resources can be accessed by Custom Node is limited.
- [custom-shaders-tutorial](https://www.raywenderlich.com/57-unreal-engine-4-custom-shaders-tutorial)

- (class FPooledDynamicMeshVertexBuffer : public FDynamicPrimitiveResource, public FRenderResource)[C:\Users\ding\Documents\github\UnrealEngine\Engine\Source\Runtime\Engine\Private\DynamicMeshBuilder.cpp]
  - see how RHILockVertexBuffer() used
- https://medium.com/@lordned/unreal-engine-4-rendering-part-4-the-deferred-shading-pipeline-389fc0175789
- [Upgrade UE4 project file](https://forums.unrealengine.com/development-discussion/c-gameplay-programming/118722-c-4-16-transition-guide)
- [Compute and Pixel shader demo in UE4](https://forums.unrealengine.com/development-discussion/c-gameplay-programming/29352-tutorial-pixel-and-compute-shaders-in-ue4)
- [UE4ShaderPluginDemo](https://github.com/Temaran/UE4ShaderPluginDemo)
- [ShadersPlus](https://github.com/GeorgeR/ShadersPlus)
