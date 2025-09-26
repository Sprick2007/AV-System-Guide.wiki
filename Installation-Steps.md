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

---

## ⚙️ AutoHotkey Installation Guide

This guide walks you through installing AutoHotkey (AHK), a powerful scripting language for Windows automation. Whether you're building launchers, hotkeys, or GUI tools for your team, this setup ensures a smooth start.

---

### 🧭 Table of Contents

- [[System Requirements](https://github.com/Sprick2007/AV-System-Guide/wiki/Installation-Steps/_edit#system-requirements)](#system-requirements)
- [[Download & Install](https://github.com/Sprick2007/AV-System-Guide/wiki/Installation-Steps/_edit#download--install)](#download--install)
- [[Verify Installation](https://github.com/Sprick2007/AV-System-Guide/wiki/Installation-Steps/_edit#verify-installation)](#verify-installation)
- [[Create Your First Script](https://github.com/Sprick2007/AV-System-Guide/wiki/Installation-Steps/_edit#create-your-first-script)](#create-your-first-script)
- [[Optional: Install SciTE4AutoHotkey Editor](https://github.com/Sprick2007/AV-System-Guide/wiki/Installation-Steps/_edit#optional-install-scite4autohotkey-editor)](#optional-install-scite4autohotkey-editor)
- [[Troubleshooting](https://github.com/Sprick2007/AV-System-Guide/wiki/Installation-Steps/_edit#troubleshooting)](#troubleshooting)

---

### 🖥️ System Requirements

| Component       | Requirement                        |
|----------------|------------------------------------|
| OS             | Windows 7, 8, 10, or 11             |
| Architecture   | 32-bit or 64-bit supported          |
| Admin Rights   | Optional, but helpful for setup     |
| Internet       | Required for download               |

---

### 📥 Download & Install

#### 1. **Visit the Official Site**
- Go to [https://www.autohotkey.com/](https://www.autohotkey.com)

#### 2. **Choose the Version**
- Click **Download AutoHotkey v2.0+** (recommended for new scripts)
- For legacy scripts, choose **v1.1** instead

#### 3. **Run the Installer**
- Double-click the downloaded `.exe` file
- Choose **Express Installation** (recommended)
- Wait for confirmation message

---

### ✅ Verify Installation

1. Press `Win + R`, type `cmd`, and hit Enter  
2. In the Command Prompt, type:

   ```
   autohotkey
   ```

3. If installed correctly, you’ll see version info or a help message

---

### 🧠 Optional: Install SciTE4AutoHotkey Editor

For syntax highlighting and debugging:

1. Visit [https://www.autohotkey.com/scite](https://www.autohotkey.com/scite)
2. Download and install SciTE4AutoHotkey
3. Associate `.ahk` files with SciTE for easier editing

---

## ⚙️ ProPresenter Installation Guide

This guide walks you through installing ProPresenter on Windows or macOS, activating your license, and preparing your system for reliable live use.

---

### 🧰 System Requirements

Before installing, make sure your computer meets these minimum specs:

| Component       | Minimum Requirement                  | Recommended for Live Use           |
|----------------|--------------------------------------|------------------------------------|
| OS             | Windows 10+ / macOS 11+              | Windows 11 / macOS 13+             |
| CPU            | Intel i5 or Apple M1                 | Intel i7/i9 or Apple M2/M3         |
| RAM            | 8 GB                                 | 16–32 GB                           |
| GPU            | Integrated graphics                  | Dedicated GPU (NVIDIA/AMD)         |
| Storage        | 10 GB free space                     | SSD with 100+ GB for media         |
| Internet       | Required for activation & updates    | Wired Ethernet recommended         |

---

### 🖥️ Step-by-Step Installation

#### 1. **Download ProPresenter**
- Visit [[renewedvision.com/propresenter](https://renewedvision.com/propresenter)](https://renewedvision.com/propresenter)
- Choose your platform: Windows or macOS
- Click **Download**

#### 2. **Install the Software**
- **Windows**: Run the `.exe` installer and follow prompts
- **macOS**: Open the `.dmg` file and drag ProPresenter to Applications

#### 3. **Launch ProPresenter**
- Open the app from your Start Menu or Applications folder
- Allow permissions if prompted (camera, microphone, network)

#### 4. **Sign In or Activate License**
- Click **Login** and enter your Renewed Vision account
- If you have a license key, enter it under **License > Register**
- For trial mode, click **Continue Without License**

#### 5. **Configure Initial Settings**
- Choose your output screens (Main, Stage Display)
- Set up your media folders and libraries
- Enable auto-save and backups under **Preferences > General**

---

### 🔐 Licensing Tips

- Licenses are per machine, not per user
- You can deactivate and transfer licenses via your Renewed Vision account
- For shared setups, use a dedicated account and password manager

---

### 🧪 Post-Install Checklist

✅ Test media playback (videos, images, audio)  
✅ Confirm output routing (screens/projectors)  
✅ Check stage display layout  
✅ Run a sample playlist with transitions  
✅ Connect remote app (optional)  
✅ Save a backup of your first show file  

---