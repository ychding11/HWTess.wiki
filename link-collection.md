<!--
## What did

## What Planned In Next
- Add Parameter validation
- Support Indexed Draw 
- Add Texture copy
  - It needs discussion 

## What in doubt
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