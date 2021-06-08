# **ECE 168 Final project proposal**

***
Zeyu Duan

***
## Features:
* Obj loader (finished):

> This module will load the model from given .obj file using the tinyObjLoader library. It's now working correctly and can be called by using loadObj <filepath/filename> in the *.test file. An example is shown below

command loadObj CSE-168-OptiX-Starter-Code-master/Scenes/final/Dragon.obj

![](https://github.com/duancifu/ECE168_Final_Porject/blob/main/Dragon_Diffuse.png)

 
* Physical based refraction & reflection (finished):

> This module handles the refraction and reflection of transparent objects. The logic of this module is that it always handle the refraction of transparent objects, but for reflection, it only handles the reflection happens inside the transparent object. For TIR, it will trace a new ray to the TIR direction, and for other inside reflection, it will trace two rays, one at the reflection direction (this ray can be disable to speed up rendering), one at refraction direction. Fresnel reflection is considered for both low to high and high to low. For the outside of transparent objects, direct and indirect lighting are evaluated as normal and eventually multiplied by the reflection factor computed from Schlick’s approximation.

* Light absorption (finished):
> This module now can correctly track the distance that a ray traveled in a transparent object. The absorption follows the Beer's Law. A simple test case is below:

![](https://github.com/duancifu/ECE168_Final_Porject/blob/main/Absorption.png)

* Homogenous volumetric rendering (finished):

* Bugs fix in GGX (in progress):
> There is a unknown bug in ggx implementation. This bug causes the noise not decreasing as the SPP increased. 

## Test Scene:

![](https://github.com/duancifu/ECE168_Final_Porject/blob/main/final_project_test_1280_~TIR.png)

Rendered with spp=1280, transparency and caustics look all good, but the cause of noise is unknown.

