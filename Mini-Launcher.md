# Mini Luancher For AV Systems
A Mini Always-on-top Windows Panel for Quick Access items. This is great for Stream when you want to hit "Start Streaming" on the window that you don't want to show the OBS Menu.

**Windows**
Download the AutoHotKey (AHK) from the [website](https://www.autohotkey.com/) and Click on "Downlaod" From here, I would download both of the Files.
Open the file and follow the basic steps, when your done you can open VS-Code or NotePad (NotePad would be great for this)
When you're in the NotePad App, you can save the file and Name it whatever you like, and then after the Naming, you have to add ".ahk" since that is going to trigger the application to work.

# Coding for the Launcher
The GUI is going to be our Interface of our Launcher.


For the Always-on-top Window, you will need to add this line of code to the top 
1. Gui, +AlwaysOnTop +ToolWindow +Owner

This shows that it is going to be Always-on-top for everything, even if it is full-screened, which is good for what we are going to use it for!


For the color of the background for the Window, it is going to be any color you would like, but for now, we will use this line of Code "Gui, Color, White" you can use any color for the background of the Window.

For Streaming, if you would like it to be on the Right side, you can put this code into the NotePad

**Position Top-Right**

2. monitorWidth := SysGet(78)
3. guiWidth := 140
4. guiHeight := 170
5. guiX := monitorWidth - guiWidth - 10
6. guiY := 10
7. myGui.Show("x" guiX " y" guiY " w" guiWidth " h" guiHeight)

