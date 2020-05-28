I started researching and asking around and came across a couple of options:   
 
* [MonoGame ][1]: is an open-source port of XNA. It supports VS2017 and .net framework - not .net core. There seems to be a small community around it but I wasn&#39;t feeling great about it  
* [Win2D ][2]: this is a WinRT projection of the Direct2D APIs. Direct2D is how a modern game like mine would talk to the graphics hardware, but Direct2D is a native C++/COM API and as much as I like C++/COM, I already do plenty of that at my day job. However, choosing Win2D meant that I needed to be a UWP app.  
* Go back to the drawing board and use Unity or Unreal. Since I&#39;m doing this project in my free time during my end-of-year &quot;use it or lose it&quot; vacation, my time is limited so I didn&#39;t feel like spending a bunch of time learning just one technology and not solving the problems that are specific to the game and problems that could teach me more than just game development skills.    
   
&nbsp;   
Win2D&#39;s top level control is a [CanvasControl][3], which is a Windows XAML element. This means you can&#39;t just jam it into your WPF markup. So now I was at a crossroads:   
 
1. Try to make a turducken: I knew you can host XAML inside a WPF app through the desktop bridge (&quot;XAML Islands&quot;). I would end up with a bit of a mess: a Desktop WPF app in .net core which hosts a XAML [WindowsXamlHost ][4] control that then hosts the Win2D CanvasControl where I can finally draw some darned pixels. I didn&#39;t love the prospect of those layers of goop but was willing to explore it. Adding a XAML island to your Desktop WPF app requires your [desktop] app to be ***packaged*** , and frankly after trying for a while, I couldn&#39;t get it to work. This is kind of embarrassing, I know the people working on islands, they&#39;re in my hallway, this **should**  be easier, I was obviously missing something obvious.  
2. Abandon .netcore 3 and VS2019 and go with MonoGame (hoping that they will support those at some point). Maybe I&#39;d be locking myself into a technology that isn&#39;t too widespread (although there are some sweet-looking games that have been written with Monogame!)  
3. Abandon Desktop and got whole-hog on UWP, and use Windows XAML for the menus and Win2D for the world drawing.    
   
&nbsp;   
I decided to go with option 3. More on the next post.     

[1]: http://monogame.net/
[2]: https://github.com/Microsoft/Win2D
[3]: http://microsoft.github.io/Win2D/html/T_Microsoft_Graphics_Canvas_UI_Xaml_CanvasControl.htm
[4]: https://docs.microsoft.com/en-us/windows/communitytoolkit/controls/wpf-winforms/windowsxamlhost

[Next](World-terraforming)