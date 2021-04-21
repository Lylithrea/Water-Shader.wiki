![](https://cdn.discordapp.com/attachments/623251304709357570/833642621175463966/unknown.png)

## Description

Shaders are commonly used when materials need to be animated. Like an outline for a character, or a shield that interacts with the environment, or in this case water. In most games, water is a shader because it needs to update a lot of vertices and thus creating an animation will require a lot of CPU power, while a shader runs on the GPU. Since a lot of games contain water, sometimes large pools of water, it will require a carefully made shader.

So for this reason I will try to find out the biggest causes of FPS drops within the water shader.
I made a water shader with a lot of functionality to check multiple possibilities where the FPS drop can be caused. 
A few of the functionalities are Refraction, Wave height, Normal mapping, and Foam. Another thing I will test is the size of the plane, and the number of vertices the plane contains. 

To create this shader I used combined multiple tutorials into a single shader, where I used the following tutorials:
* [Refraction, Foam and Water depth](https://www.youtube.com/watch?v=MHdDUqJHJxM&t=1s)
* [Water movment](https://www.youtube.com/watch?v=Vg0L9aCRWPE)
* [Water normal/texture](https://www.youtube.com/watch?v=gRq-IdShxpU)

## Performing the tests

For these tests a lot of data was necessary, thus I automated the process. I used [this tutorial](https://www.youtube.com/watch?v=sU_Y2g1Nidk&t=122s) and made some adjustments to it to fit my testing purposes.

I used the following setup to test:
* CPU: Ryzen 1700 5500k
* GPU: GTX 1070TI
* RAM: 64GB GSkill
* Board: 

## Comparing

From a lot of variables, there was no noticeable FPS change, even when having extremely high (or low) numbers. However, when I started testing to combine those extreme numbers, I noticed an interesting change in FPS by combing the following values: Wave Tiling and wave height.

![](https://cdn.discordapp.com/attachments/623251304709357570/834421207063330836/TilingWaterHeightGraph.png)

When looking at these 2 graphs, there is barely any noticeable difference in the FPS, like mentioned before.
The first graph shows the FPS when the tiling changes with each node. Each node increases the tiling by 10, which means there are more waves.
In the second graph, I change the wave height by 5, ranging from 300 to 5. Higher values mean lower waves.


![](https://cdn.discordapp.com/attachments/623251304709357570/834419116700860456/3-Untitled-copy-5.jpg)

But when I combine these 2 values, you can see a clear and harsh decrease in FPS. 
The graph starts at 10 tilings and 200 wave height. I decrease the wave height value by 10 (thus creating higher waves), once it hits 10 I reset the value to 200, and increase the tiling by 10, this goes on till I hit 150 tilings. You can see clear drops every time the wave height lowers in value.

Now what I have found is quite interesting. I use 2 wave tiling sizes, they use both the same map. Normally 1 of those is set quite big, and the other one quite a bit smaller, this causes a more realistic look. The wave bias decides the more persistent tiling, thus if I would set the bias on 0, you would only see the big waves, and on 0.5 they both are as persistent. 
I expected to see a bigger FPS drop when I would set the bias on 0.5 because the shader would need to calculate a lot more movement. 
However, the FPS increasingly got better, especially on high wave height values. Even when increasing the small movements to an enormously high amount it was more FPS performant than with the wave bias on 0.

![](https://cdn.discordapp.com/attachments/623251304709357570/834419117128679454/4-Untitled-copy-7.jpg)

As expected when the mesh has more vertices the FPS drops, however it's interesting to see how the 0.5 and 2 million vertices mesh are very close to the same FPS at the start. Even though the second line has 4 times the amount of vertices, the third line also has 4 times the amount of vertices of the second line, but the FPS drop is significantly larger.


## Analysis

Like mentioned before, a lot of the values do not impact the FPS significantly except the values "wave tiling" and "wave height". 
Graph 1 shows how these values on their own do not have a high impact on the FPS, however, when looking at graph 2, when those values are combined they have a clear drop in performance. However, this is mostly caused when both values are on their extreme side (wave tiling on the high values, and wave height on the low values). When looking at the green and yellow lines, these lines drop down very quickly at the start, this is because of the high value of the small wave tiles. This can be proven when looking at the blue line, this line shows the change of FPS when combing the wave tiling and wave height.

However, when looking at the red line, at all times this is more FPS performant than the blue line. This is caused by the bias, the original tiling (which starts at 10) is half as prominent as normal. This can also be seen when looking at the second drop, the tiling is 20, but half as prominent thus it's a similar drop as the first drop of the blue line.
This is also why every line is more efficient compared to the blue line in the end, with the exception of the yellow line. This line is equal to the blue line