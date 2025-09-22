# Mini Luancher For AV Systems
A Mini Always-on-top Windows Panel for Quick Access items. This is great for Stream when you want to hit "Start Streaming" on the window that you don't want to show the OBS Menu.

**Windows**
Download the AutoHotKey (AHK) from the [website](https://www.autohotkey.com/) and Click on "Downlaod" From here, I would download both of the Files.
Open the file and follow the basic steps, when your done you can open VS-Code or NotePad (NotePad would be great for this)
When you're in the NotePad App, you can save the file and Name it whatever you like, and then after the Naming, you have to add ".ahk" since that is going to trigger the application to work.

# Coding for the Launcher
The GUI is going to be our Interface of our Launcher. Also, the Line Numbers are showing you what it should look like for the Coding.


For the Always-on-top Window, you will need to add this line of code to the top 
1. myGui := Gui("+AlwaysOnTop +ToolWindow -Caption +Owner")
2. Gui, Color, 0x000000  ; Black background, will be made transparent
3. myGui.SetFont("s10", "Segoe UI")

This shows that it is going to be Always-on-top for everything, even if it is full-screened, which is good for what we are going to use it for!
This also hides the Title Bar, so it looks sleek.

For the color of the background for the Window, it is going to be any color you would like, but for now, we will use this line of Code "Gui, Color, White" you can use any color for the background of the Window.

For Streaming, if you would like it to be on the Right side, you can put this code into the NotePad

**Position Top-Right**

2. monitorWidth := SysGet(78)
3. guiWidth := 140
4. guiHeight := 170
5. guiX := monitorWidth - guiWidth - 10
6. guiY := 10

After you have your UI configured, you can add Buttons!
8. myGui.Add("Button", "x20 y20 w100 h30", "Start Streaming").OnEvent("Click", StartStreaming)
