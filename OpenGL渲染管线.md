
;下面是OpenGL渲染管线的示意图：（图中淡蓝色区域是可以编程的阶段）
[[文件:范例.jpg]]
===OpenGL的渲染管线主要包括===
* 准备顶点数据（通过VBO、VAO和Vertex attribute来传递数据给OpenGL）
* 顶点处理（这里主要由Vertex Shader来完成，从上图中可以看出，它还包括可选的Tessellation和Geometry shader阶段）
* 顶点后处理（主要包括Clipping,顶点坐标归一化和viewport变换）
* Primitive组装(比如3点组装成一个3角形）
* 光栅化成一个个像素
* 使用Fragment shader来处理这些像素
* 采样处理（主要包括Scissor Test, Depth Test, Blending, Stencil Test等）
