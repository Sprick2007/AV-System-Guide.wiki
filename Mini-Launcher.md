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
2. myGui.BlackColor:="Black"
3. myGui.SetFont("s10", "Segoe UI")
4. WinSetTransparent(100, myGui.Hwnd)

This shows that it is going to be Always-on-top for everything, even if it is full-screened, which is good for what we are going to use it for!
This also hides the Title Bar, so it looks sleek.

For the color of the background for the Window, it is going to be any color you would like, but for now, we will use this line of Code "Gui, Color, White" you can use any color for the background of the Window.

For Streaming, if you would like it to be on the Right side, you can put this code into the NotePad

**Position Top-Right**

5. monitorWidth := SysGet(78)
6. guiWidth := 40
7. guiHeight := 240
8. guiX := monitorWidth - guiWidth - 10
9. guiY := 10

After you have your UI configured, you can add Buttons!

**Buttons**

11. `; Streaming buttons`
11. `myGui.Add("Button", "x10 y20 w30 h30", "▶").OnEvent("Click", StartStreaming)`
12. `myGui.Add("Button", "x10 y60 w30 h30", "X").OnEvent("Click", StopStreaming)`

14. `; Recording buttons
15. `myGui.Add("Button", "x10 y110 w30 h30", "▷").OnEvent("Click", StartRecording)`
16. `myGui.Add("Button", "x10 y150 w30 h30", "||").OnEvent("Click", PauseRecording)`
17. `myGui.Add("Button", "x10 y190 w30 h30", "X").OnEvent("Click", StopRecording)`

18. `myGui.Show("x" guiX " y" guiY " w" guiWidth " h" guiHeight)`

**Functions**

19. `StartStreaming(*) {`
20. `    ; Start streaming logic`
21. `}`

23. `StopStreaming(*) {`
24. `    ; Stop streaming logic`
25. `}`

27. `StartRecording(*) {`
28. `    ; Start recording logic`
29. `}`

31. `PauseRecording(*) {`
32. `    ; Pause recording logic`
33. `}`

35. `StopRecording(*) {`
36. `    ; Stop recording logic`
37. `}`

***
# Full Code

`myGui := Gui("+AlwaysOnTop +ToolWindow -Caption +Owner")`

`myGui.BlackColor:="Black"`

`myGui.SetFont("s10", "Segoe UI")`

`WinSetTransparent(100, myGui.Hwnd)`

`monitorWidth := SysGet(78)`

`guiWidth := 50`

`guiHeight := 240`


`guiX := monitorWidth - guiWidth - 10`

`guiY := 10`



`; Streaming buttons`

`myGui.Add("Button", "x10 y20 w30 h30", "▶").OnEvent("Click", StartStreaming)`

`myGui.Add("Button", "x10 y60 w30 h30", "X").OnEvent("Click", StopStreaming)`



`; Recording buttons`

`myGui.Add("Button", "x10 y110 w30 h30", "▷").OnEvent("Click", StartRecording)`

`myGui.Add("Button", "x10 y150 w30 h30", "||").OnEvent("Click", PauseRecording)`

`myGui.Add("Button", "x10 y190 w30 h30", "X").OnEvent("Click", StopRecording)`



`myGui.Show("x" guiX " y" guiY " w" guiWidth " h" guiHeight)`



`StartStreaming(*) {`

`    ; Start streaming logic`

`}`


`StopStreaming(*) {`

`    ; Stop streaming logic`

`}`


`StartRecording(*) {`

`    ; Start recording logic`

`}`

`PauseRecording(*) {`

`    ; Pause recording logic`

`}`

`StopRecording(*) {`
`    ; Stop recording logic`
`}`