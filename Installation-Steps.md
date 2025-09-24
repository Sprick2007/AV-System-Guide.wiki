<HTML><HEAD></HEAD><BODY><!--StartFragment -->
<hr />
<h1>🎥 OBS Studio Installation Guide</h1>
<p>Welcome to the OBS Studio setup guide! This page walks you through installing OBS Studio on Windows, macOS, and Linux. OBS (Open Broadcaster Software) is a free and open-source tool for video recording and live streaming.</p>
<hr />
<h2>🖥️ System Requirements</h2>
<p>Before installing OBS, ensure your system meets the minimum requirements:</p>

Component | Minimum Requirement
-- | --
OS | Windows 10/11, macOS 11+, Ubuntu 20.04+
CPU | Dual-core processor (Intel/AMD)
RAM | 4 GB (8 GB recommended)
GPU | DirectX 10.1 compatible or OpenGL 3.5+
Storage | 200 MB free disk space


<hr />
<h2>🪟 Windows Installation</h2>
<ol>
<li><p><strong>Download OBS Studio</strong><br />
Visit the <a href="https://obsproject.com/">official OBS website</a> and click <strong>Windows</strong> to download the installer.</p>
</li>
<li><p><strong>Run the Installer</strong><br />
Double-click the <code>.exe</code> file and follow the setup wizard. Accept the license agreement and choose the default install location.</p>
</li>
<li><p><strong>Launch OBS Studio</strong><br />
After installation, launch OBS from the Start Menu or desktop shortcut.</p>
</li>
<li><p><strong>Optional: Install Virtual Camera</strong><br />
During setup, you can choose to install the OBS Virtual Camera for use in Zoom, Teams, etc.</p>
</li>
</ol>
<hr />
<h2>🍎 macOS Installation</h2>
<ol>
<li><p><strong>Download OBS Studio</strong><br />
Go to <a href="https://obsproject.com/">obsproject.com</a> and click <strong>macOS</strong>.</p>
</li>
<li><p><strong>Open the Installer</strong><br />
Open the <code>.dmg</code> file and drag OBS into your Applications folder.</p>
</li>
<li><p><strong>Grant Permissions</strong><br />
On first launch, macOS may prompt you to allow screen recording and microphone access. Go to <strong>System Preferences &gt; Security &amp; Privacy</strong> to enable these.</p>
</li>
<li><p><strong>Launch OBS Studio</strong><br />
Open OBS from your Applications folder.</p>
</li>
</ol>
<hr />
<h2>🐧 Linux Installation (Ubuntu/Debian)</h2>
<ol>
<li><p><strong>Add OBS Repository</strong></p>
<pre><code class="language-bash">sudo add-apt-repository ppa:obsproject/obs-studio
sudo apt update
</code></pre>
</li>
<li><p><strong>Install OBS Studio</strong></p>
<pre><code class="language-bash">sudo apt install obs-studio
</code></pre>
</li>
<li><p><strong>Launch OBS Studio</strong><br />
Run <code>obs</code> from your terminal or find it in your application launcher.</p>
</li>
</ol>
<hr />
<h2>✅ Post-Installation Checklist</h2>
<ul>
<li>[ ] Launch OBS and run the Auto-Configuration Wizard</li>
<li>[ ] Set your preferred resolution and FPS</li>
<li>[ ] Add sources (e.g., Display Capture, Audio Input)</li>
<li>[ ] Test recording and streaming</li>
<li>[ ] Save your scene collection</li>
</ul>
<hr />
<h2>📚 Additional Resources</h2>
<ul>
<li><a href="https://obsproject.com/wiki/">OBS Studio Quick Start Guide</a></li>
<li><a href="https://obsproject.com/forum/">OBS Forums</a></li>
<li><a href="https://www.youtube.com/results?search_query=obs+studio+setup">YouTube Tutorials</a></li>
</ul>

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Here you go, Michael—a GitHub Wiki-style installation guide for AutoHotkey that matches the clarity and accessibility of your OBS guide. It’s designed for onboarding volunteers or teammates who might be new to scripting or automation.</p>
<hr />
<h1>⚡ AutoHotkey Installation Guide</h1>
<p>AutoHotkey (AHK) is a powerful scripting language for Windows that lets you automate tasks, create custom hotkeys, and build user-friendly GUIs. This guide walks you through installing AutoHotkey and preparing your system for script development.</p>
<hr />
<h2>🖥️ System Requirements</h2>

Component | Minimum Requirement
-- | --
OS | Windows 7 or later (Windows 10/11 recommended)
CPU | Any modern processor
RAM | 2 GB (minimal footprint)
Storage | <10 MB for installation


<hr />
<h2>🪟 Windows Installation</h2>
<ol>
<li><p><strong>Download AutoHotkey</strong><br />
Visit the <a href="https://www.autohotkey.com/">official AutoHotkey website</a> and click <strong>Download</strong>.</p>
</li>
<li><p><strong>Choose Your Version</strong></p>
<ul>
<li><strong>AutoHotkey v2.0</strong> (recommended for new scripts)</li>
<li><strong>AutoHotkey v1.1</strong> (legacy support for older scripts)</li>
</ul>
</li>
<li><p><strong>Run the Installer</strong><br />
Launch the <code>.exe</code> file and follow the setup wizard. Select your preferred version (v2 is recommended for new users).</p>
</li>
<li><p><strong>Verify Installation</strong><br />
Open a new <code>.ahk</code> file in Notepad and double-click it. If AutoHotkey is installed correctly, the script will run and show an icon in the system tray.</p>
</li>
</ol>
<hr />
<h2>🧪 First Script Test</h2>
<ol>
<li><p><strong>Create a New Script File</strong><br />
Right-click on your desktop → <strong>New &gt; AutoHotkey Script</strong></p>
</li>
<li><p><strong>Edit the Script</strong><br />
Right-click the file → <strong>Edit Script</strong>, then paste:</p>
<pre><code class="language-ahk">MsgBox, Hello from AutoHotkey!
</code></pre>
</li>
<li><p><strong>Run the Script</strong><br />
Double-click the file. You should see a pop-up message.</p>
</li>
</ol>
<hr />
<h2>🧰 Recommended Tools</h2>
<ul>
<li><p><strong>SciTE4AutoHotkey</strong> – Lightweight editor with syntax highlighting<br />
<a href="https://www.autohotkey.com/scite4ahk/">Download here</a></p>
</li>
<li><p><strong>VS Code Extension</strong> – For advanced users using Visual Studio Code<br />
Search for “AutoHotkey Plus Plus” in the Extensions Marketplace</p>
</li>
</ul>
<hr />
<h2>📚 Learning Resources</h2>
<ul>
<li><a href="https://www.autohotkey.com/docs/">AutoHotkey Documentation</a></li>
<li><a href="https://www.autohotkey.com/boards/">AHK Forums</a></li>
<li><a href="https://www.reddit.com/r/AutoHotkey/">AHK Subreddit</a></li>
<li><a href="https://www.youtube.com/results?search_query=autohotkey+tutorial">YouTube Tutorials</a></li>
</ul>
<hr />
<h2>✅ Post-Installation Checklist</h2>
<ul>
<li>[ ] Create and run a test script</li>
<li>[ ] Choose your preferred editor</li>
<li>[ ] Bookmark the documentation</li>
<li>[ ] Explore hotkeys, GUIs, and automation examples</li>
</ul>

---

# ⚡ AutoHotkey Installation Guide

AutoHotkey (AHK) is a powerful scripting language for Windows that lets you automate tasks, create custom hotkeys, and build user-friendly GUIs. This guide walks you through installing AutoHotkey and preparing your system for script development.

---

## 🖥️ System Requirements

| Component       | Minimum Requirement                          |
|----------------|-----------------------------------------------|
| OS              | Windows 7 or later (Windows 10/11 recommended) |
| CPU             | Any modern processor                         |
| RAM             | 2 GB (minimal footprint)                     |
| Storage         | <10 MB for installation                      |

---

## 🪟 Windows Installation

1. **Download AutoHotkey**  
   Visit the [[official AutoHotkey website](https://www.autohotkey.com/)](https://www.autohotkey.com/) and click **Download**.

2. **Choose Your Version**  
   - **AutoHotkey v2.0** (recommended for new scripts)  
   - **AutoHotkey v1.1** (legacy support for older scripts)

3. **Run the Installer**  
   Launch the `.exe` file and follow the setup wizard. Select your preferred version (v2 is recommended for new users).

4. **Verify Installation**  
   Open a new `.ahk` file in Notepad and double-click it. If AutoHotkey is installed correctly, the script will run and show an icon in the system tray.

---

## 🧪 First Script Test

1. **Create a New Script File**  
   Right-click on your desktop → **New > AutoHotkey Script**

2. **Edit the Script**  
   Right-click the file → **Edit Script**, then paste:

   ```ahk
   MsgBox, Hello from AutoHotkey!
   ```

3. **Run the Script**  
   Double-click the file. You should see a pop-up message.

---

## 🧰 Recommended Tools

- **SciTE4AutoHotkey** – Lightweight editor with syntax highlighting  
  [[Download here](https://www.autohotkey.com/scite4ahk/)](https://www.autohotkey.com/scite4ahk/)

- **VS Code Extension** – For advanced users using Visual Studio Code  
  Search for “AutoHotkey Plus Plus” in the Extensions Marketplace

---

## 📚 Learning Resources

- [[AutoHotkey Documentation](https://www.autohotkey.com/docs/)](https://www.autohotkey.com/docs/)
- [[AHK Forums](https://www.autohotkey.com/boards/)](https://www.autohotkey.com/boards/)
- [[AHK Subreddit](https://www.reddit.com/r/AutoHotkey/)](https://www.reddit.com/r/AutoHotkey/)
- [[YouTube Tutorials](https://www.youtube.com/results?search_query=autohotkey+tutorial)](https://www.youtube.com/results?search_query=autohotkey+tutorial)

---

## ✅ Post-Installation Checklist

- [ ] Create and run a test script  
- [ ] Choose your preferred editor  
- [ ] Bookmark the documentation  
- [ ] Explore hotkeys, GUIs, and automation examples

---
