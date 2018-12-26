# Metal Notes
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
 - Metal creates Buffer with storage option: Shared, Managed and Private. There is NO Buffer Usage in Metal. How does Metal exploit Buffer performance according to Buffer Usage ?  Does mean MTLBuffer supports all access, you can read, write and updte at your will ?
- Unlike D3D, there is NO so called "Resources view" in Metal, Metal directly bind Buffers to GPU slots. It seems much simpler than D3D. So why Microsoft did not choose this way ?  Does this have performance overhead ?
  - How about Constant Buffer in Metal ?  There is no explicit API to do that. Does this mean a performance loss ?
- Create buffer frome device with **new storage**, **reuse storage**, **copy data to new storage**. It is more useful than those in D3D11 and OGL.
- Create Texture sharing Buffer data.
- immutable and mutable, performance concern.
- Buffer update is quit easy in Metal. Compared with D3D11, there is no explicit map and unmap.
  - Suppose there is a big MTLBuffer, one part of it is in a draw call, can we can update the other part of it on CPU side at the same time ?
- How about "Structed Buffer" and "Byte address buffer" in Metal?  These type are explicitly supplied in D3D.
- How about "Unordered Access View" used in Compute Shader in D3D11 ?  Does that mean all MTLBuffer support out of order accessing ?

### MTLHeap  
- MTLHeap and MTLDevice all have newBufferWithLength interface
  - It requires a descriptor to Create a MTLHeap from Device, There is no such requirements for MTLBuffer.
  - What is difference between them ?
    - MTLHeap is only target against a certain GPU, can be cached by CPU. Seems accessible by both GPU and CPU.
    - MTLHeap is used to allocate Buffers and Textures. So It focused on block memory management.
  - MTLHeap is much like D3D11Buffer accessible by both GPU and CPU depending on memory usage.
  - MTLHeap can improve memory efficiency.
  - MTLResourceOptions in Metal is like Memory Usage in D3D11

## MTLTexture
- storing formatted image data accessible to the GPU. Following is good comments in metal code.    
  > Each image in a texture is a 1D, 2D, 2DMultisample, or 3D image. The texture contains one or more images arranged in a mipmap stack. If there are multiple mipmap stacks, each one is referred to as a slice of the texture. 1D, 2D, 2DMultisample, and 3D textures have a single slice. In 1DArray and 2DArray textures, every slice is an array element. A Cube texture always has 6 slices, one for each face. In a CubeArray texture, each set of six slices is one element in the array.    
  - Create with a MTLTextureDescriptor. Create with new storage,
  - MTLTexture has a MTLBuffer object inside. We can create a texture view for buffer.
  - Support Buffer sharing across address space. Is that possible in D3D11 D3D12 ?
  - Framebuffer only texture, Textures obtained from CAMetalDrawables.
  - Create new MTLTexture Object sharing storage with different pixel format.
  - MTLTextureUsage determines how the texture be used ? read in shader, write in shader, or as a render target.
  - Read and Write for MTLTexture from CPU , **are map and unmap operation need **? 
    - In Metal, Blit Command can do Texture Copy in GPU. In D3D11, It do this by a single API call.
    - In Metal, Create Texture from an Image on disk is done by MTKTextureLoader. So MTKTextureLoader will be included if other framework wants to integrate Metal ?
  - 2DMultisample Texture, There are counterpart in D3D11. Is it required to resolve MSAA texture before copy it into non-MSAA texture in Metal ?  I found no such interface in Metal API.
  - IOSurface compatitable

## Shader Program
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



## Render Pipeline State
- MTLRenderPipelineDescriptor 
  - It is used to create MTLRenderPipelineState object from device by calling *newRenderPipelineStateWithDescriptor*
  - Vertex shader function and Fragment shader function.
    - How about shader function for tessellation and geometry stage ?
    - It is different from D3D11. 
      - D3D11 first compiles source code into byte code, then generates shader objects from byte code.
      - D3D11 binds different shader objects to Device Context at run time.
  - vertex layout description, 
  - rasterizer sample count
  - color attachment description array, so multiple attachments are possible. 
  - depth format are stencil format
    - D3D11 use Resource View to set format.
  - Tessellation related settings.
  - MTLPipelineBufferDescriptorArray, what is this ?
- **MTLDepthStencilDescriptor**
  - create **MTLDepthStencilState** object from device by newDepthStencilStateWithDescriptor
    - depthWriteEnabled
    - depthCompareFunction
-  Why not included it in MTLRenderPipelineState ? 
## Present Rendering Result in Metal

# D3D12 Notes
## Work submission
### Command Queue
- ID3D12CommandQueue Provides methods for submitting command lists, synchronizing command list execution, instrumenting the command queue, and updating resource tile mappings. [doc on microsoft](https://docs.microsoft.com/en-us/windows/desktop/api/D3D12/nn-d3d12-id3d12commandqueue)
- Command Queues of all types (3D, compute and copy) share the same interface and are all command-list based.
  - Command List type determines Command Queue Type.
- Command Queue is an abstraction to GPU Engine and affects how engine scheduled. 
  - So Interface for synchronization such as Wait(), Signal() are all handled by Command Queue.
- [Command Queue synchronization](https://docs.microsoft.com/en-us/windows/desktop/direct3d12/user-mode-heap-synchronization).

### Command List
- ID3D12CommandList is created by [CreateCommandList()](https://docs.microsoft.com/en-us/windows/desktop/api/D3D12/nf-d3d12-id3d12device-createcommandlist). 
  - It is GP-Buffer in NV GPU containing an ordered set of commands that the GPU executes.
  - So it is a kind of GPU Resource. Interface ID3D12CommandAllocator serves this purpose.
  - ID3D12CommandAllocator 
    - The command allocator object corresponds to the underlying allocations in which GPU commands are stored. It is GP-Buffer in NV GPU.
    - [ID3D12CommandAllocator can be reused](https://docs.microsoft.com/en-us/windows/desktop/api/d3d12/nn-d3d12-id3d12commandallocator).

## Resources
- Resources in D3D12 is grouped into 3 categories: committed, placed, reserved. I feel memory management in D3D12 is a little complicated.
- committed resource has both VA and PA. It is the common one since DX9.
- placed resource is a pointer to a certain region of a heap. Is it a GPU pointer or CPU pointer ?
- reserved resource has its own unique GPU virtual address space. It is hard to understand.

# Blogs for Other Graphic API
- [directx-12 overview](https://blogs.msdn.microsoft.com/directx/2014/03/20/directx-12/)
- [root-signatures-dx12](https://docs.microsoft.com/en-us/windows/desktop/direct3d12/root-signatures)
- [gpu-driven-rendering](http://on-demand.gputechconf.com/gtc/2016/presentation/s6138-christoph-kubisch-pierre-boudier-gpu-driven-rendering.pdf)
- [commandlistapproaching-zerodriveroverhead](https://www.slideshare.net/tlorach/opengl-nvidia-commandlistapproaching-zerodriveroverhead)