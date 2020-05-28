I mentioned I had implemented some basic notions of a model. Part of it was implementing terrain and populating an empty grid world with meaningful terrain content. But how?   
&nbsp;   
The approach I took was what made sense to me at the time and it works better than I expected to be honest.   
 
1. Initialize every cell in the grid to Rock terrain. This is easy if Rock corresponds to the value 0 in your TerrainKind enum :)  
2. Decide how water-y your world is. Then plop some oceans in:   
 1. Choose a location in the world at random (uniformly distributed x,y in [0,N-1]x[0,N-1])  
 2. Choose a mean radius ocean radius and variability (std. deviation) as well as a water &quot;budget&quot;  
 3. While budget &gt; 0   
 1. Budget--  
 2. Generate two random gaussian values of mean 0 and the specified stdev: dx, dy  
 3. Set the cell at x+dx, y+dy to Ocean     
   
   
This might hit the same cell twice and that&#39;s desirable (hence why the unconditional budget--). We want irregularly shaped oceans/patches of terrain. Note that the same algorithm can be used for other kinds of terrain that behaves in a patchy way: deserts, jungles, forests, etc.   
 
4. Some terrains only happen between certain latitudes so it&#39;s useful to constrain the generated values between those latitudes. No point in creating a jungle at the poles.    
   
 
3. Now we need to create latitudinal (is that a word?) terrains, such as ice caps/tundra. A similar approach as above, where instead if choosing the x, y at random we start with y being the desired latitude and pick x uniformly, and dy following a normal distribution with mean=0 and some stdev.  
4. Finish by plopping on the rest of the terrains. Taigas happen at higher latitudes than jungles so it&#39;s important to try things out to get a somewhat meaningful look.    
   
&nbsp;   
This model still **doesn&#39;t**  take into account elevation which will be super important because elevation/plate tectonics indirectly determines the types of terrain available (e.g. it&#39;s unlikely to find grasslands high up in the mountains; it&#39;s too dry for grass to grow abundantly).   
&nbsp;   
[![clip_image001.png][1]][1]   
&nbsp;   
[![clip_image002.png][2]][2]   
&nbsp;   
I was pretty happy with it; sometimes the worlds would have a couple of larger oceans and then a few lakes, with some fjords and isthmi (first time I&#39;m using this word ever!).   
[![clip_image003.png][3]][3]     

[1]: LOCAL_FILE_PATH/clip_image001.png "clip_image001.png"
[2]: LOCAL_FILE_PATH/clip_image002.png "clip_image002.png"
[3]: LOCAL_FILE_PATH/clip_image003.png "clip_image003.png"

[Next](Converting-to-XAML-and-Win2D)