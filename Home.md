Welcome to the HWTess wiki!

## This is misc and will be removed late
### Add a global shader into UE4 and use console variable to test
- choose file to edit[\Engine\Source\Runtime\Renderer\Private\DeferredShadingRenderer.cpp]()
- [Reference page for UE4.20](http://rcaloca.blogspot.com/2018/01/adding-global-shaders-to-ue4-v20.html)
- I want to know the following things about shader in UE4
  - How is Shader compiled ? Bytecode keep in memory ?
  - How is Shader Object created in case of different graphic lib such as D3D11, OGL? 
  - How are those Shaders combined to form a complete pipe ?
  - Is there any special constraints on writing shader file ?

### My Analysis
- [\Engine\Source\Runtime\Windows\D3D11RHI\Private\D3D11Shaders.cpp]() Handles all D3D11 shader objects creation such as Vertex shader, Domain Shader, Hull Shader, Geometry Shader, Compute Shader and Pixel shader. These are handled by [class FD3D11DynamicRHI]().