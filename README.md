# Documentation of the task 07-Terrain

## Author
Anastasia Grigoryan

## Command line arguments
-w        ---Width of window. <br />
-h        ---Height of window. <br />
-t        ---File-name of texture. Default = "logo.png". <br />
-s        ---Size of terrain. Should be power of 2 <br />
-r        ---Roughness(Hausdorff coefficient) for scale z coordinate of vertex. <br />

## Input data
Input : -t logo340x340w.png -s 512 -r 50 
![Output](-s512-r50OneSubdiv.png)
This vizualization of terrain also uses one level of subdivision.

## Commands
**Keyboard commands** to change the terrain triangle mesh:
* **Subdivide** the mesh - S.
* **Updivide** the mesh - U.

# My solution
I used recommended simple and efficient
[Diamond-square algorithm](https://en.wikipedia.org/wiki/Diamond-square_algorithm).
I created simple grid[i,j], there i - is x coordinate, j - y coordinate and grid[i,j] is z coordinate. For each element of grid i calculated z coordinate(height), based on height i also calculated RGB values(water,grass,mountain). After that i calculated normals via cross product of vertices that creates triangle with that vertex for that i calculate normal right now.
And after that i added all that information to vertexBuffer.
Also i calculated indexBuffer based on my grid[,]. For each vertex i created 2 tringles: first one between its element, next element in the grid and diagonal element, and the second one is between its element, element in the grid under that element and diagonal element.
For subdivision and and Updivision i used this strategy:
I re-upload the whole `VB` and `IB` every time subdivision/updivision is required.

## Use of AI
[https://chat.openai.com/share/2d30314f-985e-4dcf-8b0e-83fab9f8c7b7 ](https://chat.openai.com/share/8f7a5869-56c9-408d-8f2a-cf2d6117ebc0)
I expired by this description of algorithm, but i should do it myself as this one worked not correctly. 

# Images

![Screenshot](-s128-r30.png)
Example of terrain visualization for size 128x128 and roughness of 30.

![Screenshot](-s512-r50OneSubdiv.png)
Example of terrain visualization for size 512x512 and roughness of 30. Also one level of subdiv was used.
