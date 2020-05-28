There are a number of projects out there that do climate simulation and/or visualization   
 
* World Engine  
* [http://climateengine.org/ ][1]   
   
&nbsp;   
&nbsp;   
One thing that was in the back of my mind is that my original temperature model didn&#39;t give meaningful results when I plugged terrain albedos, and that makes sense for several reasons:   
 
* First of all I was using each cell&#39;s terrain&#39;s albedo instead of the average **cloud**  albedo. I had fixed that right away because I was obviously getting ridiculous values but I wasn&#39;t sure why that was. Basically, light arrives at our planet (the side that is illuminated anyway) and about 30% of it is reflected away by the atmosphere/clouds. The rest is sent down to the ground.    
   
 
* Temperature isn&#39;t a local phenomenon - so you can&#39;t take the albedo for a single cell and assume that temperature is going to be that much different the next cell over. Temperature has to fluctuate in a gradient.    
   
 
* Even when applying the cloud albedo to the formulas, this will give an average temperature of -18 C which is 33 degrees C colder than the world average of 15 C. This is, somewhat unsurprisingly, because of the greenhouse effect. Without an atmosphere, we get pretty accurate results (see e.g. numbers for Mars). But when we have an atmosphere like is the case of Earth or Venus, the numbers can be a little off (but significantly enough) or reeeeally off like in the case of Venus (300-400 C difference).    
   
So it will be important that my temperature model take into account the % of different gases, specifically greenhouse gases. This makes sense considering that SimEarth did have a model for CO2 / N2 / O2 distribution.   
&nbsp;     

[1]: http://climateengine.org/