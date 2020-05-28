At this point I had a basic game albeit slow, and had to convert it from WPF to XAML before I could replace my world grid with a Win2D rendering that could give me *at least*  60 fps.    
Originally my solution file was:   
 
* Model (class library, .net core 3)  
* App (Windows Desktop, WPF, .net core 3)  
* Tests (NUnit, .net core 3)    
   
&nbsp;   
So I created a new solution and started moving files over and commenced the more-daunting-than-it-should-be task of migrating to Windows XAML:   
 
* Model (class library, UWP, C#)  
* App (XAML, UWP, C#)  
* Tests (MSTest, UWP, C#)    
   
I was surprised that I couldn&#39;t keep my model or tests intact; converting those wasn&#39;t too bad though. The method/class attributes are different between NUnit and MSTest but straightforward. The model changes were simple enough. The big ticket item was converting a bunch of WPF markup (and code behind) to XAML.   
&nbsp;   
As I started migrating elements, I started keeping some notes on differences in types/behaviors or missing features. What comes next is a somewhat raw brain-dump. I shared my notes with my team at work since they&#39;d be interested in hearing first hand something our customers might run into.   
&nbsp;   
I spent some time trying to convert a fairly simple app (a little game I’m writing in my free time) from using WPF to Windows XAML.   
Below are some notes I took of the gaps I found or where the most pain was felt. I’d love some feedback/thoughts on whether I’m missing an easier way.   

# Choosing which technology to use   
 
1. Unity: learning curve is steep  
2. Desktop | WPF | .net core 3: Easy to get going quickly. Integrates seamlessly with ADO pipeline/Github actions.    
   
 
* However, can’t use MonoGame (doesn’t work with .net core, only with full framework).  
* Also can’t use Win2D directly since it requires UWP  
* Tried creating a turducken of Desktop WPF &gt;&gt; Windows XAML Island &gt;&gt; Win2D canvas but couldn’t get packaging to work (app throws on InitializeComponent complaining about max tested version)    
   
 
3. UWP | Windows XAML: Lots of impedance mismatch/missing fairly basic functionality. Some available through MUX.    
   
 
* Can use Win2D  
* GitHub actions integration TBD. Testing the app itself seems a lot harder than through nunit.    
   

# Converting an app’s menu UI from WPF to WinUI   
&nbsp;   
Impedance mismatch   
My projects started as:   
 
1. .net core 3 C# class library  
2. .net core 3 Desktop WPF app  
3. .net core 3 NUnit tests    
   
&nbsp;   
It was a very tedious manual task to convert all of these. I expected the WPF-&gt;WXAML to be a bunch of work but I didn’t expect having to do so much manual work even for a).   
&nbsp;   
WPF: Menu/MenuItem/MenuSubItem   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Header   
UWP XAML: MenuBar/MenuFlyoutItem/MenuFlyoutSubItem   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Title, Text   
&nbsp;   
Missing functionlity    
 
* Keyboard shortcuts   
 * KeyboardAccelerators are a pain, instead of saying Text=”_File” I have to write a bunch of XAML markup    
 
* Commanding   
 * MenuFlyoutItem Command type doesn’t accept a string.  
 * ApplicationCommands doesn’t exist?  
 * Need to write your own ICommand instead of specifying the name of a method that gets called    
 
* Can’t extend TextBlock (all system types are sealed) – which breaks my app (I subclass TextBlock to draw some sprites in my game prototype)  
* Can’t style based on other types? How do I achieve this?    
   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt; Grid.Resources &gt;    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt; Style  TargetType =&quot;local:RadioToggleButton&quot;  BasedOn =&quot;{ StaticResource  { x : Type  ToggleButton }}&quot;/&gt;    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/ Grid.Resources &gt;    
 
* ScrollViewer   
 * PanningMode  
 * CanContentScroll (attached prop)    
 
* Window   
 * Title  
 * Width  
 * Height  
 * Ability to create multiple windows/MDI type UI?  
 * Constrained to the window + popups + ContentDialog    
 
* Popup   
 * StaysOpen  
 * PopupAnimation  
 * AllowsTransparency  
 * Placement    
 
* UserControl   
 * Show &#224; ShowAsync    
 
* DockPanel  
* Brushes helper class – need to either replicate its functionality or create solid color brushes at runtime  
* SystemSounds.Beep.Play() – need to roll your own  
* TextBlock   
 * Background    
 
* CoreDispatcher   
 * BeginInvoke  
 * Invoke  
 * Must change lots of things to be async, lambdas aren’t Action&lt;&gt; anymore, it’s incompatible with Button.Click ‘s type.    
 
* Rectangle   
 * Background  
 * ToolTip (instead use TooltipService.SetToolTip)    
 
* StatusBar missing    
   
&nbsp;   
&nbsp;   
Tests:   
 
* In WPF, it uses NUnit. Easy integration w/ADO+GH because .netcore pipeline is trivial  
* In UWP, it uses MSTest. Hard to test the App itself (not just the model, but testing the actual UI e.g. for responsiveness).  
* Test Attributes are different   
 * Can you even order tests in MSTest?    
 
* Assert class   
 * Throws &#224; ThrowsException&lt;&gt;    
 
* Can’t really do UI Tests, need to use CodedUI? Is this even supported anymore? Golden path feels legacy here.   
 * CodedUI uses .NET Framework 4.5.  
 * Will this even work in GH?    
   
   
&nbsp;   
&nbsp;   
There are three buckets of concerns:   
 
1. **Impedance mismatch** : UWP has types with the same names as WPF types but their behaviors/APIs/properties are different.  
2. **Feature parity** : UWP doesn’t have all the features I used in WPF. Replicating it in UWP is either a lot harder or sometimes impossible/unfeasible.  
3. **Dev experience** : When it comes to CI/CD and Testing, developing for UWP seems a lot harder    
   
&nbsp;   
I also found that I wasn’t alone in a lot of the problems I ran into, people on stackoverflow had run into them.   
Take for example this:   
[https://stackoverflow.com/questions/43542165/make-radio-button-appear-as-toggle-button-in-uwp][1]   
WPF:   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;RadioButton Style = &quot; {StaticResource { x :Type ToggleButton}} &quot; /&gt;    
UWP:   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 97 lines of markup, bound to break any time and impossible to debug.   
&nbsp;   
&nbsp;     

[1]: https://stackoverflow.com/questions/43542165/make-radio-button-appear-as-toggle-button-in-uwp

[Next](Viewport-control)