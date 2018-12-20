<!--
## What did
- Implement Command Context by Metal API.
  - I suppose "Command Context" is something like a GP-Buffer containing "GPU commands" which would be submitted to GPU for executing. So It provides interface to pack GPU command and submit the packed command.
  - It would contain a Command Buffer for storing and Command Encoder for packing.
  - It has three kinds of Command Context: Render, Compute, Copy.
  - The implementation is intuitive: add a C++ wrapper for raw Metal API.
- Implement Device Context, which implement abstract interfaces of AVirtualDevice in OGS.
  - Most interfaces implemented or partly implemented.
  - Some interfaces are left empty for discussion
    - Resource view related, Geometry Shader related
    - RasterizerState, DepthStencilState, BlendState related
    - Shader Objects Related
- Considerations about Resource Copy.
  - synchronize or asynchronize ? Command context just pack the copy command in buffer. We can do following:
    - just pack it wait for a later time to submit with other packed commands.
    - submit it immediately.
    - submit it and wait for completion. I randomly choose this one in implementation.
  - I give up the old way in D3D11 and D3D12, That is "map src and dst buffer, cpu copy, umap."
    - I feel this use case is unreasonable.
    - It is complicated.
    - Only there is a real requirement, can we support cpu copy.
    - In my implementation, Only GPU copy is supported.
- Index buffer binding.
  - There is no need to bind IB in Metal.
  - I just record it in state of VD.
  
 
## What Planned
- Add Parameter validation
- Support Indexed Draw 
- Implement Compute related API.
  - It seems lack of Compute resource related API in OGS.
- Add Texture copy
  - It needs discussion because Metal provides a small granularity in Texture copy.
  - We can do much more than just copy two texture or parts of two texture.

## What in doubt
- Resources copy between Texture and Buffer.
  - Metal provides several API to do this.
  - OGS VD abstract API support that ?
- Shader Object is stored in render pipe state in Metal.
  - How to Clear.
  - Why must clear.
- OutputStream
  - There is NO GS in Metal.
  - Need to confirm with Apple How they handle GS.
- SetTarget ClearTarget
  - There is NO Render Target view in Metal
  - Metal regard render target as color attachments.
  - Current implementation in OGS mismatch with that in Metal.
- ClearTexture
  - Clear Texture bound in state of VD.
  - Is still need to call Metal API to clear Hardware setting ?
  - How about clearBuffer and Clear other HW states ?
  - It may need to confirm with Apple Engineer.
  - It would be better to give example why we need to do so.
- RasterizerState, DepthStencilState, BlendState
  - There is no such exact counterpart in Metal.
  - They are scattering all around in render pipe state.
  - It needs a discussion and Examples to demo usage. 
- SetTexture
  - Set textures for a range of slots by single call in Metal is not used by OGS.
  - Similar problems for other resources such as buffer and sampler.

## What maybe improved.
- SetTargets
  - Invalidate viewport, sccisor and apply newly setting from target.
  - OGS incurs one more viewport state change, maybe improved.

-->

- [diaryofagraphicsprogrammer](https://diaryofagraphicsprogrammer.blogspot.com/2018/03/triangle-visibility-buffer.html)
- [screen-space-glossy-reflections](http://roar11.com/2015/07/screen-space-glossy-reflections/)
- [Hi-Z Screen-Space Cone Tracing](http://what-when-how.com/Tutorial/topic-547pjramj8/GPU-Pro-Advanced-Rendering-Techniques-174.html)