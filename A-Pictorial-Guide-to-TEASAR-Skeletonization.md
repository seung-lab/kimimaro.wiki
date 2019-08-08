# Introduction

Below is an illustrated guide for the basic outline of how Kimimaro skeletonizes a label in a 3D image. For clarity, this guide does not necessarily present the steps in the same order as the code does. There are some deviations from base TEASAR which will be noted. We also do not cover the important effects of e.g. `fix_branches` or `fix_borders`, nor do we cover the Preamble or handling of multiple labels. The idea is to give you a basic intuition for the algorithm so that the more detailed descriptions become intelligible. 

If this guide is helpful for people, I might expand it.

# Short Narrative

This algorithm works by finding a root point on a 3D object and then serially tracing paths via dijksta's shortest path algorithm through a penalty field to the most distant unvisited point. After each pass, there is a sphere (really implemented as a circumscribing cube) that expands around each vertex in the current path that marks part of the object as visited.

# Guide
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669795-02b5a080-b95f-11e9-9196-61901f08c28a.jpeg" />
<p>1. TEASAR Skeletonization 2D Examples. You have a shape. A shape with a Y-fork in it is depicted.</p>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669796-02b5a080-b95f-11e9-9906-99c5bd3702ce.jpeg" /> 
<p>2. Raster scan to find a foreground voxel. This finds an arbitrary foreground voxel.</p>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669797-02b5a080-b95f-11e9-98a0-188e20a2bf10.jpeg" /> 
<p>3. Find the furthest point from this starting voxel. This is the root.</p>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669798-02b5a080-b95f-11e9-8a5e-eac27489a4fb.jpeg" />
<p>4a. Create a penalty field to guide skeletons through the center of the shape. D(x,y,z) is the euclidean distance of each pixel from the boundary. (L2 norm).</p>
<p>i.e. we are computing the <a href="https://github.com/seung-lab/euclidean-distance-transform-3d/">Euclidean Distance Transform</a>. For example, here is the distance transform of a square:</p>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62671288-43fc7f00-b964-11e9-97fa-cff393a1f3d8.png" alt="Euclidean distance transform of an isotropic dimension square. The square is colored in a gradient that is dark at the edges and bright in the center. There is a fringe of brightness along the diagonals." />
<br>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669799-02b5a080-b95f-11e9-8580-2cdb95aef0b9.jpeg" alt="A dumbbell shape colored with stippling to show a darker rim and a lighter interior." />
<p>4b. Create a penalty field to guide skeletons through the center of the shape. <b>P</b>(x,y,z) is a field that is valued low in the center of an object and high at the edges. (Darker is higher value).</p>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669800-02b5a080-b95f-11e9-882d-45fca22d48bc.jpeg" alt="Showing PDRF equation." />
<p>4c. Showing the equation of the Penalized Distance from Root Field (PDRF). <code>P(x,y,z) = k * (1 - D / max(D)^1.01) ^ r</code> where <code>k</code> and <code>r</code> are the user specified constants <code>pdrf_scale</code> and <code>pdrf_exp</code> respectively. 1.01 is arbitrary (and a deviation from TEASAR). The typical value for <code>k</code> is about 100,000. The typical range for <code>r</code> is between 1 and 16 and is defaulted to 4.</p>
<img width=512 src="https://user-images.githubusercontent.com/2517065/62669801-02b5a080-b95f-11e9-8188-a22720e9b98c.jpeg" alt="Showing augmented PDRF equation." />
<p>Sometimes the value of P(x,y,z) can collapse lower than float32 precision which would cause the skeleton path to wander randomly. We add a small gradient to provide direction in those cases. P(x,y,z) = k * (1 - D / max(D)^1.01) ^ r + D<sub>r</sub> / max(D<sub>r</sub>). This is a deviation from TEASAR.</p>
<p>D<sub>r</sub> is a field of geodesic distances from the root.</p>

<img width=512 src="https://user-images.githubusercontent.com/2517065/62669802-02b5a080-b95f-11e9-8bd5-30b9636ff658.jpeg" alt="Drawing a path from point s (the root) to point t through the original Y-fork shape." />
<p>5. Use Dijkstra's shortest path algorithm to draw a path from the root (s) to the target (t), which is the most geodesicaly distant point from s, through the penalty field P. In original TEASAR, the selection of the target involved the PDRF, but we found the results were more sensible by using just the distance from source field.</p>

<img width=512 src="https://user-images.githubusercontent.com/2517065/62669804-034e3700-b95f-11e9-9ce0-6ac6b0d675b6.jpeg" alt="The region of the shape (and some outside of the shape) surrounding the previously drawn path is invalidated." />
<p>6. Invalidate foregound voxels by rolling a ball of dynamic radius <code>r(x,y,z)</code> down the path.</p>
<p><code>r(x,y,z) = scale * D(x,y,z) + const</code> where <code>D(x,y,z)</code> is the value of the distance transform at that voxel. <code>scale</code> and <code>const</code> are user provided.</p>

<img width=512 src="https://user-images.githubusercontent.com/2517065/62669806-034e3700-b95f-11e9-9e5d-717fe82970b8.jpeg" alt="A path is drawn from root s to a new point t on the other branch of the Y-fork that was not invalidated." />
<p>7. Draw a path to the next surviving max distance point and invalidate. Repeat until no foreground voxels survive.</p>



