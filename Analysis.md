![](https://cdn.discordapp.com/attachments/623251304709357570/833642621175463966/unknown.png)

## Description

Shaders are commonly used when materials need to be animated. Like an outline for a character, or a shield that interacts with the environment, or in this case water. In most games, water is a shader because it needs to update a lot of vertices and thus creating an animation will require a lot of CPU power, while a shader runs on the GPU. Since a lot of games contain water, sometimes large pools of water, it will require a carefully made shader.

So for this reason I will try to find out the biggest causes of FPS drops within the water shader.
I made a water shader with a lot of functionality to check multiple possibilities where the FPS drop can be caused. 
A few of the functionalities are Refraction, Wave height, Normal mapping, and Foam. Another thing I will test is the size of the plane, and the number of vertices the plane contains. 

## Performing the tests


## Comparing


## Analysis