*If you're not familiar with the basics of the skeletonization procedure, check out this [visual tutorial](https://github.com/seung-lab/kimimaro/wiki/A-Pictorial-Guide-to-TEASAR-Skeletonization)!*

Newcomers to Kimimaro often lack an intuition for how to set parameters. Most of the time, the defaults are fine and you shouldn't need to touch them, with the exception of `scale` and `const` which control the detail capture sensitivity of the procedure. `scale` and `const` control the radius of the invalidation sphere according to the equation:  

`r(x,y,z) = scale * D(x,y,z) + const` 

Where the units of `D(x,y,z)` and `const` are physical units (e.g. nanometers), `scale` is dimensionless, and the output is in physical units. `D(x,y,z)` is the euclidean distance to the boundary of the shape at that voxel.

However, what does that mean practically?  

![Depiction of four different situations where const varies but scale is set to zero.](https://user-images.githubusercontent.com/2517065/62669807-034e3700-b95f-11e9-9d1d-7b28822a2425.jpeg)  

<p>If we set scale = 0 we can get some insight into what const does. <b>(top left)</b> const is set to a value smaller than the radius of a tube. This results in inadequate masking (circles) and provides space for multiple additional paths to be traced. The blue path traced to point t2 is the second path traced. Many more would come after it. <b>(top right)</b> We use a const larger than the radius of the tube, which results in sufficient masking that no additional paths are traced. <b>(bottom left)</b> We have a branched structure and use a radius slightly larger than the width of the tube. This provides sufficient masking along the first path, and allows the second path the be discovered, traced, and masked sufficiently. <b>(bottom right)</b> We use a const value much larger than the typical width of the tube. This obscures a bump that could either be a legitimate feature we'd like to skeletonize or an aberrant feature we would like to ignore.</p>

![Depiction of two situations where scale varies but const is set to zero.](https://user-images.githubusercontent.com/2517065/62669808-034e3700-b95f-11e9-8b6a-dd3f94f578e9.jpeg)

<p>If we instead hold const to 0 and allow scale to vary, we can gain insight into its function. <b>(top)</b> 
 With scale = 1, in this tube with a bulge in it, assuming it is perfectly symmetrical, the distance transform will give a radius that will allow it to be perfectly masked. <b>(bottom)</b> With scale = 0.5, only a fraction of the volume is masked along the path. Note the increase in masking volume in the bulge interior and the trailing off in size at the ends of the path.</p>
