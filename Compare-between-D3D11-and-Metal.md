- waiting for update...

<!--

# Resource Management
## Input Layout vs  MTLVertexDescriptor
## Shader Program
## Rasterizer Mode, Blend Mode, DepthStencil Mode
## Vertex Buffer, Index Buffer, constant buffer
## Texture

---
# Render Pipe Control
## Resources view Bind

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