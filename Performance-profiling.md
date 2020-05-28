The profiler also showed that I had several bottlenecks that were unrelated to my rendering (that is, in my model, i.e. World.Tick()):   
 
* Lots of uses of Math.Cos - this had to do with calculating the cosine of a cell&#39;s latitude which comes into play when trying to calculate the solar irradiance (amount of light that arrives from the sun at a given latitude). A cell isn&#39;t going to change its latitude once its set up, so calculating its latitude (which depending on the projection can involve calculating trig functions or not) as well as the cosine of the latitude, can be [memoized ][1] which is a fancy name for caching or remembering it. Trading memory for speed.  
* Lots of uses of Math.Pow   
 * Some climatological models have some quantity raised to some unusual power (one that comes to mind is calculating the [maximum water vapor saturation pressure ][2], which has not only exponentials where the exponents are non-linear, but has a fractional power too:    
   
   
[![clip_image001.png][3]][3]   
 
* A lot of the uses of Math.Pow were really trying to square a number. I would have expected the JITer to optimize things out but it ended up calling Math.Pow (which when jitted, called the CRT). I would have expected some optimization to happen but who knows…    
   
Changing those uses of Math.Pow with a simple &quot;return x * x;&quot; extension method on double/float brought down that cost a lot.   
 
* To calculate a cell&#39;s temperature I used [Stefan-Boltzmann&#39;s law ][4] which states that the irradiance is proportional to the fourth power of the temperature. This means in order to get the temperature I need to take a fourth root (hello, Math.Pow(x, .25f)). I switched it to doing Math.Sqrt(Math.Sqrt(x)) which became a lot faster.    
   
&nbsp;   
However it can be orders of magnitude faster. A friend pointed me to a trick that was apparently used in Quake II - calculating square roots is apparently used a lot in games and other applications that need to do raytracing. Here&#39;s an article that describes the O(1) solution to calculating [fast inverse square roots][5].   
&nbsp;   
Then I started reading about floating point instruction sets and how even &quot;back in the day&quot; we had assembly instructions like fsqrt, then read some more about SSE and MMX. This was a fascinating clickhole where I learned about DirectCompute, DirectX&#39;s API for writing highly-parallel algorithms that run in the GPU which has a **lot**  of cores - albeit slower than your CPU&#39;s - so that it can execute SIMD (single instruction, multiple data), in other words, parallel operations *really*  efficiently. The videos I watched on this (on Channel9) included a discussion of how to simulate cloth using a mesh of springs that have 3 types of coupling (structural , shear , and bend , corresponding to the diagram below)   
&nbsp;   
[![clip_image002.png][6]][6]   
In every game loop iteration, the game needs to solve physics for a huge mesh of springs that are all connected to each other as above, and has to do so in real time. Luckily a bunch of smart people have devised efficient algorithms to get stable approximations to what this kinds of loaded spring physics will look like when encountering some force, e.g. wind.   
&nbsp;   
&nbsp;   
&nbsp;   
[![clip_image003.png][7]][7]   
&nbsp;   
&nbsp;   
&nbsp;   
&nbsp;   
&nbsp;   
&nbsp;   
&nbsp;   
&nbsp;     

[1]: https://en.wikipedia.org/wiki/Memoization
[2]: https://www.engineeringtoolbox.com/water-vapor-saturation-pressure-air-d_689.html
[3]: LOCAL_FILE_PATH/clip_image001.png "clip_image001.png"
[4]: https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law
[5]: https://en.wikipedia.org/wiki/Fast_inverse_square_root
[6]: LOCAL_FILE_PATH/clip_image002.png "clip_image002.png"
[7]: LOCAL_FILE_PATH/clip_image003.png "clip_image003.png"

[Next](Procedural-generation)