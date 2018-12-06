- waiting for update...

/<!--
- Metal explicitly divides GPU job into three categories: Render, Compute, Copy.
  -  It is more fit for Modern GPU arch.
- How about state query of rendering and computing ?
  -  Is there an explicitly Types of APIs to do that ?
- How about Geometry Shader in Metal ?
- How about Blend Mode in Metal ?
- Compared with D3D11, It has much less Stages. It put them into two categories: Vertex and Pixel.
- Metal interleaves Compute into Rendering deeply.

## Resources
### MTLBuffer
  - It is used to store **unformatted** data accessible to GPU.
  - Create buffer frome device with **new storage**, **reuse storage**, **copy data to new storage**. It is more powerful than those in D3D11.
  - Create Texture sharing Buffer data.
  - immutable and mutable, performance concern.
  - Buffer update in CPU is quit easy. Compared with D3D11, there is no explicit map and unmap.
  - How about "Structed Buffer" in D3D11 ? 
    - By this type, we can treat GPU Buffer as an array of a user defined type.
  - How about "Unordered Access View" used in Compute Shader in D3D11 ? 
  - There is no so called "Resources view" in D3D11, Metal directly bind Buffers to GPU slots. And It distinguishs Fragment and Vertex. 
  - How about **Constant Buffer** or **Uniform Buffer** in Metal ? Because There is no explicit API to do that.
  
- MTLHeap and MTLDevice all have newBufferWithLength interface
  - It requires a descriptor to Create a MTLHeap from Device, There is no such requirements for MTLBuffer.
  - What is difference between them ?
    - MTLHeap is only target against a certain GPU, can be cached by CPU. Seems accessible by both GPU and CPU.
    - MTLHeap is used to allocate Buffers and Textures. So It focused on block memory management.
  - MTLHeap is much like D3D11Buffer accessible by both GPU and CPU depending on memory usage.
  - MTLHeap can improve memory efficiency.
  - MTLResourceOptions in Metal is like Memory Usage in D3D11

- MTLTexture, storing formatted image data accessible to the GPU. Following is good comments in metal code.    
  > Each image in a texture is a 1D, 2D, 2DMultisample, or 3D image. The texture contains one or more images arranged in a mipmap stack. If there are multiple mipmap stacks, each one is referred to as a slice of the texture. 1D, 2D, 2DMultisample, and 3D textures have a single slice. In 1DArray and 2DArray textures, every slice is an array element. A Cube texture always has 6 slices, one for each face. In a CubeArray texture, each set of six slices is one element in the array.    
  - Create with a MTLTextureDescriptor. Create with new storage,
  - MTLTexture has a MTLBuffer object inside. So we create a texture view for buffer.
  - Support Buffer sharing across address space. Is this possible in D3D11 ?
  - Framebuffer only texture, Textures obtained from CAMetalDrawables.
  - Create new MTLTexture Object sharing storage with different pixel format.
  - MTLTextureUsage determines how the texture be used ? read in shader, write in shader, or as a render target.
  - Read and Write for MTLTexture from CPU , **are map and unmap operation need **? 
    - In Metal, Blit Command can do Texture Copy in GPU. In D3D11, It do this by a single API call.
    - In Metal, Create Texture from an Image on disk is done by MTKTextureLoader. So MTKTextureLoader will be included if other framework wants to integrate Metal ?
  - **2DMultisample Texture, what's this in D3D11** ?
  - IOSurface compatitable

- Shader Program
  - Share the same definitions between Metal and Metal Shading Language.
  - How Metal Shading language are compiled and linked ? 
    - Metal provides no APIs to do this, instead, it depends on external tools to compile and archive them as a library.
    - These tools are integrated with Xcode.
    - After library archived, Create a Default Library from Device by API **newDefaultLibrary** . 
    - Then Pick Shader Function from it.
  - Compared with OGL and D3D11, Metal gives less control, is that a good thing ?

- MTLFunctionConstantValues
  - control function by a dynamic way. CPU manipulates GPU resources.

- MTLIndirectCommandBuffer
  - It is a GPU Device Resource, It is neither different from MTLBuffer nor MTLTexture.
  - It stores encoded GPU Commands.
    - They are **Indirect Commands**, represented by Metal class **MTLIndirectRenderCommand**.
    - These commands are executed from Compute Shader. So GPU can issue draw calls by itself in this way.

- Argument Buffer
  - A MTLBuffer is used to reduce CPU overhead of binding resources by different API calls.
  - It stores resource bindings of Buffers, textures and samplers.
    - So there is an encoder helping to encode those bindings into Argument Buffer.
  - **There is no corresponding in D3D11** ?

- MTLFunction
  - A handle to to intermediate Metal Shading code.
  - Storing informations of intermediate code, such as function type, vertex attribute.
  - message newArgumentEncoderWithBufferIndex: 
    - Used to create an Argument Buffer Encoder to encode arguments into a MTLBuffer at a certain binding point, the layout of the encoded Buffer is identical to that in Metal Shading Code.
  - MTLFunction is something like a bridge between Metal Shading Code and Objective-C.
  - There is **NO** such mechanism in D3D11.
  - **MTLArgumentEncoder** This type maybe tightly coupled with MTLFunction
    - Encode Resource bindings and Store them in an Argument Buffer(MTLBuffer).
    - Supported bings: Buffer, Texture, Sampler, Render Pipe State, Constant Data, ICB.

- MTLRenderPassDescriptor
  - It is a description of output of the Render Pass, it is **NOT** present in D3D11.
  - It is like FrameBuffer in OGL.
  - What role does it play in rendering process ?
    - It contains a set of attachments that are rendering destination for pixels generated by a rendering pass.
    - Attachment array of color, depth, stencil. 
    - Visibility Result buffer. How this buffer is written and queried ?
    - Layered Rendering, Tile Shading 
    - Sample position operations of Multi-Sample technique
    - So How does D3D11 do these things ?
  - It is used to create "Render Command Encoder" from commandBuffer by renderCommandEncoderWithDescriptor

- Render Command Encoder
  - Mostly it is used to describe GPU commands it can encode.
  - It is created from Command Buffer with a Render Pass descriptor. But for Compute and Blit, There is no such constraints.
  - GPU command Examples:
    - Contains an implicit "ClearColor" command.
    - Set "Render Pipe State"
    - Set Buffers and Update buffers for Vertex and Fragment
    - Those "buffer updates" in D3D11 requires "map" and "unmap".
    - Set Textures 
  - Command Encoder is 1:1 to A Render Pass. 
    - There is no a Metal class or protocol to describe Render Pass. It is more a concepts than others in Rendering.

- Command Buffer
  - It encodes and packs "GPU Commands" explicitly by a "Command Encoder"
  - Each thread can have its own "Command Buffer" and operates on it.
  - It has a addCompletedHandler interface to add call back function when command buffer completed execution.
- Command Queue
  - It is a little like **Device Context** in D3D11.
  - It is thread safe which is much fit for multi-threading environment.
  - Command Buffer can encoded with different encoders serially, So a Command Buffer may contain render commands, compute command, blit command.
---

- **MTLDepthStencilDescriptor**
  - create **MTLDepthStencilState** object from device by newDepthStencilStateWithDescriptor
    - depthWriteEnabled
    - depthCompareFunction


- MTLRenderPipelineDescriptor 
  - render pipe states in Metal
    - Vertex shader function and Fragment shader function.
      - It is different from D3D11. 
      - D3D11 first compiles source code into byte code, then generates different shader objects from byte code.
      - D3D11 binds different shader objects to Device Context dynamically at run time.
    - vertex layout description, 
    - rasterizer sample count
    - color attachment description array, so multiple attachments are possible. 
    - depth format are stencil format
      - D3D11 use Resource View to set format.
    - Tessellation related settings.
    - MTLPipelineBufferDescriptorArray, what is this ?
    - How about shaders in tessellation and geometry stage ?
  - It is used to create MTLRenderPipelineState object from device by calling *newRenderPipelineStateWithDescriptor*
    - Is MTLRenderPipelineState to create a GPU representation from the description ? 

# Present Rendering Result

-->

# Blogs for Other Graphic API
- [directx-12 overview](https://blogs.msdn.microsoft.com/directx/2014/03/20/directx-12/)