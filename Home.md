Welcome to the HWTess wiki!

## UE4 Learning (This will be removed late)
### Add a GlobalShader into UE4 and use console variable to Control
- choose file to edit[\Engine\Source\Runtime\Renderer\Private\DeferredShadingRenderer.cpp]()
- [Reference page for UE4.20](http://rcaloca.blogspot.com/2018/01/adding-global-shaders-to-ue4-v20.html)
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

//<!--
### Integration of different Graphic API in UE4

- [\Engine\Source\Runtime\Windows\D3D11RHI\Private\D3D11Shaders.cpp]()
  - Handles all code about D3D11 shader objects creation such as Vertex shader, Domain Shader, Hull Shader, Geometry Shader, Compute Shader and Pixel shader. These are handled by [class FD3D11DynamicRHI]().
- 

-->