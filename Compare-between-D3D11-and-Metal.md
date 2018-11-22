- waiting for update...

<!--

# Resource Management
- Metal explicitly divides GPU job into three categories: Render, Compute, Copy.
  -  It is more fit for Modern GPU arch.
- Argument Buffer
  - MTLBuffer used to reduce GPU overhead.
  - It combines Buffers textures and samplers into one CPU API call
  - There is no such things in D3D11.
- MTLBuffer, storing **unformatted** data accessible to the GPU
  - Create buffer frome device with **new storage**, **reuse storage**, **copy data to new storage**. It is more powerful than those in D3D11.
  - Create Texture sharing Buffer data.
  - immutable and mutable
- MTLTexture, storing formatted image data accessible to the GPU. Following is good comments in metal code.    
> Each image in a texture is a 1D, 2D, 2DMultisample, or 3D image. The texture contains one or more images arranged in a mipmap stack. If there are multiple mipmap stacks, each one is referred to as a slice of the texture. 1D, 2D, 2DMultisample, and 3D textures have a single slice. In 1DArray and 2DArray textures, every slice is an array element. A Cube texture always has 6 slices, one for each face. In a CubeArray texture, each set of six slices is one element in the array.    
  - Create with a MTLTextureDescriptor. Create with new storage,
  - MTLTexture has a MTLBuffer object inside.
  - Buffer shared across address space.
  - Framebuffer only texture, Textures obtained from CAMetalDrawables.
  - Create new MTLTexture Object sharing storage with different pixel format.
  - Read and Write operation for MTLTexture, **are map and unmap operation need **? 
  - 2DMultisample Texture, what's this in D3D11 ?
  - IOSurface compatitable
## Input Layout vs  MTLVertexDescriptor
## Shader Program

## Rasterizer Mode, Blend Mode, DepthStencil Mode

## Vertex Buffer, Index Buffer, constant buffer
- MTLHeap and MTLDevice all have newBufferWithLength interface
  - what is difference between them ?
    - MTLHeap is only target against a certain GPU, can be cached by CPU. Seems accessible by both GPU and CPU.
    - MTLHeap is used to allocate Buffers and Textures. So It focused on block memory management.
  - MTLHeap is much like D3D11Buffer accessible by both GPU and CPU depending on memory usage.
  - MTLResourceOptions is like Memory Usage in D3D11



- MTLRenderPassDescriptor
  - It is **NOT** present in D3D11.
  - What role does it play in rendering process control?
  - It is used to create "Render Command Encoder" from commandBuffer by renderCommandEncoderWithDescriptor
- Render Command Encoder
  - Contains an implicit "ClearColor" command.
  - Set "Render Pipe State"
  - Set Buffers and Update buffers for Vertex and Fragment
    - Those "buffer updates" in D3D11 requires "map" and "unmap".
  - Set Textures 
- MTLFunctionConstantValues
  - control function a dynamic way. CPU manipulates GPU resources.
- Command Buffer
  - It packs "GPU Commands" explicitly by a "Command Encoder"
  - Each thread can have its own "Command Buffer" and operates on it.
  - It has a addCompletedHandler interface to add call back function when command buffer completed execution.
- Command Queue
  - It is much like DeviceContext in D3D11.
  - It is thread safe which is much fit for multi-threading environment.
---
# Render Pipe Control
## Resources view Bind
- MTLDepthStencilDescriptor
  - create MTLDepthStencilState object from device by newDepthStencilStateWithDescriptor
- MTLVertexDescriptor
- MTLRenderPipelineDescriptor 
  - Almost all render pipe states are included
    - Vertex shader and Fragment shader, source code or binary ?
      - It is different from D3D11. 
      - D3D11 first compiles source code into byte code, then generates different shader objects from byte code.
      - D3D11 binds different shader objects to Device Context dynamically at run time.
    - vertex layout description, rasterizer sample count
    - color attachment description array, 
    - depth format are stencil format
      - D3D11 use Resource View to set format.
    - Tessellation stage related settings.
    - MTLPipelineBufferDescriptorArray, what is this ?
    - How about shaders in tessellation and geometry stage ?
  - It is used to create MTLRenderPipelineState object from device by calling *newRenderPipelineStateWithDescriptor*
    - Is MTLRenderPipelineState to create a GPU representation from the description ? 
# Interact with window system

-->