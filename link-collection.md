<!--
## What to do in next loop
- Parameter validation
- Indexed Draw 
- Shader Object is stored in render pipe state in Metal.
  - How to Clear.
  - Why must clear.
- OutputStream
  - Wait for confirm with Apple.
- SetTarget
- ClearTarget
  - Wait for design because of no exact counterpart in Metal.

## Problem List
- ClearTexture
  - Clear Texture bound in state of VD.
  - Is still need to call Metal API to clear Hardware setting ?
  - How about clearBuffer ?
- SetTargets
  - Invalidate viewport, sccisor and apply newly setting from target.
  - OGS incurs one more viewport state change.
- RasterizerState, DepthStencilState, BlendState
  - There is no such exact counterpart in Metal
- SetTexture
  - Set textures for a range of slot in Metal is not used.
-->

- [diaryofagraphicsprogrammer](https://diaryofagraphicsprogrammer.blogspot.com/2018/03/triangle-visibility-buffer.html)
- [screen-space-glossy-reflections](http://roar11.com/2015/07/screen-space-glossy-reflections/)
- [Hi-Z Screen-Space Cone Tracing](http://what-when-how.com/Tutorial/topic-547pjramj8/GPU-Pro-Advanced-Rendering-Techniques-174.html)