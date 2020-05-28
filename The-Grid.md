The world should be a rectangular grid because that&#39;s easy to reason about, implement, and understand. Each cell in the grid represents a piece of the world, the cell&#39;s background color represents what kind of terrain it is (e.g. Tundras are white, forests are dark green, deserts are dark orange). Then I figured I want to have animals, and for the purpose of the prototype I made it so a cell in the world can have 0 or 1 animals, and the animals are represented by a one letter text. That way it conveys the proof of concept and lets me figure out gameplay logic, architectural issues, design/technology decisions, up front.   
&nbsp;   
So I started with an architecture that was basically: 1) a model, 2) a view/the app, and 3) some basic tests   
The tests tested basic model stuff: I can roundtrip grid position coordinates to longitude/latitude, I could set the terrain on a cell, tested random number generator logic. I also added some basic integration tests (I can start a world and tick it). The tests were written in Nunit. Everything ran on dotnet and was hosted on github. My github actions/pipeline onboarding was trivial, there was very little to do. Basically you say: dotnet build myproj.sln , dotnet test myproj.sln . Done, no fussing about.    
&nbsp;   
I had added a WPF Slider whose value was data-bound to a ScaleTransform on my WPF Grid. My Grid was inside a ScrollViewer so I could move in all cardinal directions, however I could only move so far (until &quot;the end of the world). This felt unnatural and I wanted a more realistic feel (see my post on Viewport control later). Regardless, I had a functional prototype running.   
&nbsp;   
Soon it became apparent I had a problem. My game was slow. I mean: sloooooo-o-o-ow.   
&nbsp;   
With a world as small as 100x100, this meant WPF had to not only keep in memory 10000 cell elements but also had to deal with 10k dependency properties times the number of DPs on WPF&#39;s TextBlock. I was getting maybe one refresh every 400-800 ms on a ~40x40 grid, and up to 1.5s for 100x100. My app&#39;s working set was about 180-200 MB. The menu UI was easy to set up and worked great, all the menus and buttons were data-bound to the models, and all that was fine. But my game isn&#39;t going to work this way, I needed something better.   
&nbsp;

[Next](Technology-investigations)