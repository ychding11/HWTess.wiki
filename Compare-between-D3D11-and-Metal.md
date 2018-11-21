- waiting for update...

<!--

# Resource Management
## Input Layout vs  MTLVertexDescriptor
## Shader Program
## Rasterizer Mode, Blend Mode, DepthStencil Mode
## Vertex Buffer, Index Buffer, constant buffer
- MTLHeap and MTLDevice all can newBufferWithLength: what is different ?
- MTLResourceOptions is much like Memory Usage in D3D11
## Texture
- MTLRenderPassDescriptor
  - what role does this structure play ?
  - create render command encoder object from commandBuffer by renderCommandEncoderWithDescriptor
- MTLFunctionConstantValues
  - control function a dynamic way. CPU manipulates GPU resources.
- Command Buffer
  - addCompletedHandler, block to be called when this command buffer has completed execution.
---
# Render Pipe Control
## Resources view Bind
- MTLDepthStencilDescriptor
  - create MTLDepthStencilState object from device by newDepthStencilStateWithDescriptor
- MTLVertexDescriptor
- MTLRenderPipelineDescriptor 
  - almost all render pipe states are included
    - including vertex shader and fragment shader.
    - including vertex layout description, rasterizer sample count
    - including color attachment description array, 
    - depth format are stencil format are separated ?
    - tessellation stage related settings.
    - MTLPipelineBufferDescriptorArray, what is this ?
    - how about shaders in tessellation and geometry stage ?
  - create a MTLRenderPipelineState object from device by calling *newRenderPipelineStateWithDescriptor*
    - is this to create a GPU representation from the description ? 
# Interact with window system

-->