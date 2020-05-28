I&#39;m a software developer at Microsoft in the UI platforms team; our team is responsible for a lot of UI frameworks: [Windows Common Controls][1], [Windows Ribbon][2], [WPF][3], [Windows XAML][4]/[WinUI][5] and most recently, [React Native for Windows][6]. Fun trivia, at one point I worked on the Splash framework (which was used for Windows Phone&#39;s internal apps) as well as DirectUI/DUI (which is an internal-to-Windows framework used extensively since Windows XP; system UI has been migrating to XAML as the company aligned onto it).   
&nbsp;   
I knew tons of games are written in Unity, so I did a quick investigation and figured that yes, it would probably be the right decision for a game to be written using a game engine but…the learning curve seems pretty steep - and I&#39;m not looking to ship anything anytime soon, this is more of a research/personal edification project. I wanted to have code running today, not in a couple of months.   
&nbsp;   
I did know that I wanted a development platform/workflow that was modern: VSCode or Visual Studio based, and C#/.net. I chose to start with a .net core 3 (since that&#39;s the new hotness) as a Windows Desktop app.   
&nbsp;   
I started trying to prototype a game&#39;s UI in WinForms (which is basically .net controls that wrap the Windows Common Controls library). This was a short-lived effort. .net core is great because everything is streamlined and golden path. You can get a console app up and running pretty quickly with just VSCode. However when I tried ding a Winforms app in VS2019, the toolbox seemed to only have a few controls, and a lot of controls that I felt I needed were missing. Rather than fight the system and use an old technology anyway, maybe I should use something newer and less manual-labor-intensive?   
&nbsp;   
Up until now I had never really gotten deep into WPF myself, so I figured &quot;let me try it out.&quot;   
 I mean I&#39;ve worked on Windows XAML for a couple of years, so ***how different can WPF be*** ?   
I was able to use the WPF designer in VS and get a simple UI working pretty quickly, within a day I had menus, a menu bar, and a grid, all running on WPF on .net core 3. I was pretty excited.   
&nbsp;   
I started researching climate models, how different terrains have different [albedo][7] which factors into the temperature, atmospheric pressure gradients cause winds, which carry moisture from oceans, terrain elevation can determine whether a wind current can make it through the elevation or not, etc. Things started to get pretty complicated (and still are, meteorological/climatological models are **hard** !). This is some of the most math/physics intensive stuff I&#39;ve done in the last decade - but I really like both math and physics, so no biggie, just a lot of hard work. Long story short, I implemented a basic - very incomplete - climate [object] model and started to think about and prototype a way to display the world.      

[1]: https://docs.microsoft.com/en-us/windows/win32/controls/common-controls-intro
[2]: https://docs.microsoft.com/en-us/windows/win32/windowsribbon/windowsribbon-introduction
[3]: https://docs.microsoft.com/en-us/dotnet/framework/wpf/
[4]: https://docs.microsoft.com/en-us/previous-versions/windows/apps/hh700354(v=win.10)
[5]: https://docs.microsoft.com/en-us/uwp/toolkits/winui/
[6]: https://github.com/microsoft/react-native-windows/
[7]: https://en.wikipedia.org/wiki/Albedo

[Next](The-Grid)