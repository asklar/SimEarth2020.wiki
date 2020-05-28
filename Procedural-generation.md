I watched a few youtube videos on &quot;procedural [content] generation&quot; esp as it relates to world/map building and learned some stuff about simplex noise. Within a couple of hours I had built a little sandbox to play with simplex noise parameters and # of layers to generate a heightmap that rendered onto a win2d canvas. The simplex noise code came from a nuget package.   
One problem that came up pretty quickly was that the noise generated in 2D is discontinuous at the edges.   
To work around this problem I generated noise in 3D instead, and sampled it on the surface of a sphere. The noise library I&#39;m using seems to have some discontinuity problems (resetting the random seed causes it to add discontinuities to the noise). However sampling on the surface by adding a random sampling [azimuthal and elevational] offset seems good enough. In some cases you can see that the projection truly elongates continents when they&#39;re towards the poles, etc. which looks weird.   
I also added a metric of what % is water (deep or shallow) so that when I generate a map I can toss out worlds that are too dry or too wet.   
&nbsp;   
[![clip_image001.png][1]][1]   
&nbsp;   
[![clip_image002.png][2]][2]   
&nbsp;   
[![clip_image003.png][3]][3]   
&nbsp;   
[![clip_image004.png][4]][4]   
&nbsp;   
[![clip_image005.png][5]][5]   
&nbsp;   
[![clip_image006.png][6]][6]   
&nbsp;   
[![clip_image007.png][7]][7]   
&nbsp;   
[![clip_image008.png][8]][8]   
&nbsp;   
&nbsp;   
[![clip_image009.png][9]][9]   
&nbsp;     

[1]: LOCAL_FILE_PATH/clip_image001.png "clip_image001.png"
[2]: LOCAL_FILE_PATH/clip_image002.png "clip_image002.png"
[3]: LOCAL_FILE_PATH/clip_image003.png "clip_image003.png"
[4]: LOCAL_FILE_PATH/clip_image004.png "clip_image004.png"
[5]: LOCAL_FILE_PATH/clip_image005.png "clip_image005.png"
[6]: LOCAL_FILE_PATH/clip_image006.png "clip_image006.png"
[7]: LOCAL_FILE_PATH/clip_image007.png "clip_image007.png"
[8]: LOCAL_FILE_PATH/clip_image008.png "clip_image008.png"
[9]: LOCAL_FILE_PATH/clip_image009.png "clip_image009.png"

[Next](State-of-the-art)