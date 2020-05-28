After converting my slow-but-functional app to UWP XAML, I had an even slower app. XAML is spiritually descended from WPF but manages to be slower and more bloated. I had to quickly move to Win2D.   
Getting set up with Win2D was trivial, just reference the Win2D.uwp nuget package, add a CanvasControl (or in my case a CanvasAnimatedControl) to your XAML markup and you&#39;re off to the races.    
&nbsp;   
My world grid is an aerial view of the world, and I knew I wanted to have a world navigation model that felt natural even if I wasn&#39;t doing any 3D rendering. So I built a Viewport class which renders to my canvas, with the following behavior (roughly in the order the features were added):   
 
* **Zoom** : Even in the WPF case I had hooked up a Slider to my Grid&#39;s RenderTransform+ScaleTransform so that it zoomed in/out as you dragged the Slider. The game will have large-scale phenomena (such as climate events) as well as small-scale behavior (animal populations), so it&#39;s important that the user can navigate across these levels of detail. With Win2D I knew I had to implement zooming myself which was honestly the easiest piece anyway.  
* **Translation** : Since the world might be larger than the size of my canvas at the current zoom level, I needed a way to traverse the world (i.e. adjust the start point of my viewport&#39;s view)  
* **Scroll inertia** : I wanted a smooth as-non-blocky-as-possible scroll. This meant I had to introduce and experiment with different [easing functions ][1] and figure out what felt best.  
* **Testability:** I built the control and all of my code against pretty clean architectural guidelines; interfaces and dependency injection allow mocking the unimportant parts of the code and testing what actually matters.    
   
One problem I ran into was that Win2D is a UWP library which means:   
 
1. All of its types are sealed - this is a WinRT requirement.  
2. Its interfaces are private (this isn&#39;t a WinRT requirement but it just happens to be how Win2D is built)    
   
I struggled with converting my WPF nunit test to UWP MSTest. In the WPF NUnit test, my test ran with access to creating my app&#39;s App object so I had access to pretty much anything. In the UWP MSTest world, my test is running in its own UWP app, separate from my actual app, and not even in the same package family. I tried to work around this by turning all of the layers into WinRT components but this meant:   
 
* All types must be sealed - bad for testability  
* All types that are inherited from or contained must be WinRT types - this meant you can&#39;t contain or implement a lot of generic interfaces, you can&#39;t have multidimensional arrays ( *int[,]* )  
* Honestly I hit a lot of dead ends here, it looks like your mainpage.xaml must be in your app&#39;s assembly, it cannot be in a separate WinRT component, otherwise your app crashes during InitializeComponent on the native framework side.    
   
Finally I landed on the following architecture:   
 
* App - XAML markup and event handlers  
* Controller - contains game logic/state, directs the view and reads from the Model  
* Model - contains my basic types for terrain, animals, climatological concepts, etc.  
* Tests - this lets me take a step forward without [too many] taking steps back  
* Viewport - the logic for this magical thing that lets me show you the world.    
   
 
* **Wrap-around**  in both up/down and left/right directions: I liked the idea of having you be able to navigate in one direction and if you kept going you&#39;d end up at the same place you started. After all this is a spherical planet we&#39;re going to simulate! And it has to do this in both directions. This means that as you near the end of the grid, we have to start showing you content from the beginning of the grid.  
* **Virtualization** : only paint what you&#39;re going to show - with larger worlds this becomes increasingly important. No point in painting offscreen content that we&#39;re not going to show the user anyway.    
   
Up to this point I got acceptable results - 50-60 fps - if I was zoomed in close enough (anything lower than 30% felt pretty sluggish, especially with lots of critters moving). Below 10% I got maybe 1-2 fps, pretty bad.   
 
* **Blitting** : if we are zoomed way out, I wanted to start showing you multiple copies of the world (as many as fit into the viewport). But it doesn&#39;t make sense to redraw every cell multiple times, so instead we draw the world once (starting at the viewport&#39;s start position), and then copy that bitmap (blit) across the whole viewport.  
* **Smart diffing** : The animals on the world grid are going to move fairly often. The terrain can change in response to atmospheric conditions and climatological events, but this is a slow process (timescale is a different topic I&#39;ll cover at some point). So there is an opportunity to cache and save on expensive drawing operations.   
 * Iteration 0: Draw the background (terrain) offscreen onto a bitmap that&#39;s saved.    
   
   
Continue with the steps for iteration N.   
 
* Iteration N:   
 * Draw the last cached background  
 * For every background cell, if the cell&#39;s display has changed since its last render, draw it. This means we have to memoize what parameters might cause a cell to have to re-render. In my case it&#39;s pretty simple: pixel position X, Y in the canvas (so that if we move the viewport we re-render), and zoom scale. I ended up adding another condition which triggers re-rendering which is whether the animal on the cell, if any, changes.  
 * Draw the foreground (animals). Not every cell is going to have animals so this is fairly quick.    
   
   
With smart diffing and blitting I was able to get really good frame rates, upwards of 100 fps.    
Given the high frame rates, I was able to start adding some complexity to my rendering. Instead of rendering a single text character for every animal, I draw a bitmap, with transparency, which I created in Paint.NET. I figure I could do sprites and add some in-cell movement and even rotations but I haven&#39;t done so yet.   
&nbsp;   
I did however implement what I call **MicroMoves** . Originally, when an animal wanted to move it just chose an adjacent cell at random, and the two cells traded (that is, swapped) their animals. This was fine but felt too blocky. With MicroMoves, an animal decides to move from e.g. cell [10,20] to [11,20]. The trade happens as before so now the animal belongs to cell [11, 20]. However I keep a distance from target variable in my animal, which at the time of the trade is calculated to be the difference between current and targeted cell, so the initial distance will be [-1, 0]. Then, while the L2 norm of this vector is greater than some threshold, we diminish this distance somehow. In practice I&#39;ve played with exponential decay as well as constant velocity:   
[![clip_image001.png][2]][2]   
Both are interesting, so at every tick I toss a coin and choose one strategy for that tick.   
&nbsp;   
&nbsp;   
A lot of the perf-related considerations about the Viewport control came as a result of analyzing my app&#39;s performance in the VS Profiler. It&#39;s a great tool I hadn&#39;t had the opportunity to use before.     

[1]: https://easings.net/en
[2]: LOCAL_FILE_PATH/clip_image001.png "clip_image001.png"

[Next](Performance-profiling)