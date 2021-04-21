![](https://cdn.discordapp.com/attachments/623251304709357570/833642621175463966/unknown.png)

## Description

Shaders are commonly used when materials need to be animated. Like an outline for a character, or a shield that interacts with the environment, or in this case water. In most games, water is a shader because it needs to update a lot of vertices and thus creating an animation will require a lot of CPU power, while a shader runs on the GPU. Since a lot of games contain water, sometimes large pools of water, it will require a carefully made shader.

So for this reason I will try to find out the biggest causes of FPS drops within the water shader.
I made a water shader with a lot of functionality to check multiple possibilities where the FPS drop can be caused. 
A few of the functionalities are Refraction, Wave height, Normal mapping, and Foam. Another thing I will test is the size of the plane, and the number of vertices the plane contains. 

## Performing the tests


## Comparing

From a lot of variables, there was no noticeable FPS change, even when having extremely high (or low) numbers. However, when I started testing to combine those extreme numbers, I noticed an interesting change in FPS by combing the following values: Wave Tiling and wave height.

![](https://cdn.discordapp.com/attachments/623251304709357570/834421207063330836/TilingWaterHeightGraph.png)

When looking at these 2 graphs, there is barely any noticeable difference in the FPS, like mentioned before.
The first graph shows the FPS when the tiling changes with each node. Each node increases the tiling by 10, which means there are more waves.
In the second graph, I change the wave height by 5, ranging from 300 to 5. Higher values mean lower waves.


![](https://cdn.discordapp.com/attachments/623251304709357570/834419116700860456/3-Untitled-copy-5.jpg)

But when I combine these 2 values, you can see a clear and harsh decrease in FPS. 

![](https://cdn.discordapp.com/attachments/623251304709357570/834419117128679454/4-Untitled-copy-7.jpg)

As expected when the mesh has more vertices the FPS drops, however it's interesting to see how the 0.5 and 2 million vertices mesh are very close to the same FPS at the start. Even though the second line has 4 times the amount of vertices, the third line also has 4 times the amount of vertices of the second line, but the FPS drop is significantly larger.


## Analysis