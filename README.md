# 📦 Packaging Windows Apps with PyInstaller and Inno Setup

![PyInstaller 6](https://img.shields.io/badge/PyInstaller-6-3776AB?logo=python&logoColor=white)
![Inno Setup 6 and 7](https://img.shields.io/badge/Inno%20Setup-6%20%7C%207-264de4)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup?label=updated)](https://github.com/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Packaging-Windows-Apps-PyInstaller-Inno-Setup.pdf)**

## 📖 Overview
**Packaging Windows Apps with PyInstaller and Inno Setup** walks you from a Python script, or any app folder, to files you can hand to other people. It covers:
- turning a Python app (such as a Tkinter tool) into a `.exe` with **PyInstaller**, from a quick one-line build to a repeatable `.spec` file;
- bundling data files and icons, and finding them again when the app runs;
- why antivirus programs sometimes flag one-file builds, and what to do about it;
- testing on a clean machine before you ship;
- building a proper Windows installer with **Inno Setup**, from the command line;
- shipping a zip for portable use and updates;
- code signing with `signtool`, and the trade-off of shipping unsigned;
- putting the finished files on GitHub as a release.

A Sources section links to the official PyInstaller, Inno Setup, Microsoft and GitHub documentation for each step.

## ⚠️ Important Notes
* **Unsigned apps trigger a SmartScreen warning.** Users see **Windows protected your PC** and have to click **More info** ▸ **Run anyway**. Section 12 explains signing, and how to ship responsibly without it.
* **Never ask users to turn off their antivirus.** If your build is flagged, report it as a false positive (Section 6).
* **PyInstaller builds for the system it runs on.** A build made on Windows only runs on Windows. Build a macOS or Linux version on that system.
* **Only bundle what you're allowed to share.** Fonts, icons, images and libraries all come with licenses. Include their license files with your app.
* **Keep certificates and passwords out of your project folder** and out of Git. Anyone with your signing certificate can sign malware in your name.

## 🚀 How to Use
Download the PDF above, or read on below. For a Python app, work through Sections 2 to 7 to get a working `.exe`, then Sections 8 to 13 to package and publish it. For a Node, Electron or other app that already builds its own folder, start at Section 8. Section 14 ties every step into one release script.

This guide works alongside these others:
* [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) - Setting up the virtual environment PyInstaller runs in.
* [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) - Installing PyInstaller and your app's libraries safely.
* [Publishing to GitHub with the GitHub CLI](https://github.com/ImmuneMoon/Publishing-to-GitHub-with-gh) - Signing in to `gh`, creating repositories, and releases.
* [Hosting App Releases on Your Own Domain with Cloudflare R2](https://github.com/ImmuneMoon/Hosting-App-Releases-on-Your-Own-Domain) - Serving your installers and updates from your own domain instead of GitHub Releases, with a signed update list.
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - Installing Python and Git with winget, plus everyday terminal commands.
* [Batch Image and 3D Tools](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow#43-make-a-windows-ico-icon) - Building a multi-size `.ico` for your app with Pillow.
* [Learn Game Development](https://github.com/ImmuneMoon/Learn-Game-Development#8-shipping-your-game) - Shipping a game, including Python games packaged with PyInstaller.

---

<!-- guide:start -->

Throughout, replace:

| Placeholder | With |
|---|---|
| `<your-folder>` | your app's project folder |
| `app.py` | your app's main script |
| `MyApp` | your app's name, without spaces |
| `1.2.0` | the version you're releasing |
| `<owner>/<repo>` | your GitHub account (or organization) and repository name |

## Contents

1. [How the Pieces Fit Together](#1-how-the-pieces-fit-together)
2. [Install PyInstaller in Your App's Environment](#2-install-pyinstaller-in-your-apps-environment)
3. [A Quick One-File Build](#3-a-quick-one-file-build)
4. [Build from a Spec File](#4-build-from-a-spec-file)
5. [Data Files and Icons](#5-data-files-and-icons)
6. [Antivirus Warnings and One-File Builds](#6-antivirus-warnings-and-one-file-builds)
7. [Test on a Clean Machine](#7-test-on-a-clean-machine)
8. [Install Inno Setup](#8-install-inno-setup)
9. [Write a Minimal Installer Script](#9-write-a-minimal-installer-script)
10. [Compile the Installer from the Command Line](#10-compile-the-installer-from-the-command-line)
11. [Ship Updates as a Zip](#11-ship-updates-as-a-zip)
12. [Code Signing with SignTool](#12-code-signing-with-signtool)
13. [Release the Files on GitHub](#13-release-the-files-on-github)
14. [Putting It Together: a Release Script](#14-putting-it-together-a-release-script)
15. [Troubleshooting](#15-troubleshooting)
16. [Sources](#16-sources)

---

## 1. How the Pieces Fit Together

| Tool | What it does |
|---|---|
| **PyInstaller** | Bundles a Python app, the Python interpreter and every library it uses into a `.exe`. The people who run it don't need Python installed. |
| **Inno Setup** | Wraps a folder of files into one `setup.exe` that installs them to **Program Files**, adds a Start menu shortcut, and registers an uninstaller. It's free, and it doesn't care what language the app was written in. |
| **`Compress-Archive`** | PowerShell's built-in zip command. Handy for a portable copy that runs without installing. |
| **`signtool`** | Microsoft's tool for adding a digital signature, which tells Windows who made the file. |
| **`gh`** | The GitHub command line, used here to publish the finished files as a release. |

The usual flow:

```
app.py      ──PyInstaller──────▶  dist\MyApp\MyApp.exe  (plus its files)
dist\MyApp  ──signtool──────────▶  signed MyApp.exe      (optional)
dist\MyApp  ──Inno Setup (ISCC)─▶  release\MyApp-Setup-1.2.0.exe
dist\MyApp  ──Compress-Archive──▶  release\MyApp-1.2.0.zip
release\*   ──gh release create─▶  a GitHub release people download from
```

> **Not a Python app?** Node, Electron and other desktop apps usually have their own build step that produces a folder containing the `.exe`. Skip to Section 8 and point Inno Setup at that folder instead of `dist\MyApp`. Everything from there on is the same.

---

## 2. Install PyInstaller in Your App's Environment

PyInstaller bundles whatever is installed in the Python environment it runs from. Install it in your app's own **virtual environment** (venv), next to only the libraries your app needs, so the build stays small and predictable. [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#5-create-a-virtual-environment) explains virtual environments in more depth, and its [Section 9](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#9-upgrade-rebuild-or-delete-a-venv) shows how to rebuild one cleanly before a release build.

To open PowerShell in your project folder: in File Explorer, open the folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens in that folder. Type or paste each command below, and press **Enter** after each.

1. Open PowerShell in your project folder and create the environment, if you haven't already:
   ```powershell
   cd <your-folder>
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   `cd <your-folder>` moves into your project folder (type its full path in place of `<your-folder>`; a window opened from the folder's address bar is there already). `python -m venv .venv` makes the environment in a new `.venv` folder. `.\.venv\Scripts\Activate.ps1` switches this window to it, until the window closes.
   - **Went well:** no message from the first two lines, then the prompt starts with `(.venv)`.
   - **`Python was not found; run without arguments to install from the Microsoft Store`:** Python isn't installed. The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) shows installing it with winget. Then open a new PowerShell window in the folder and start again.
   - **`... cannot be loaded because running scripts is disabled on this system`:** run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (Section 14 explains it), then the activate line again.
   - **The window:** keep it open for the next steps. If you close it, open PowerShell in the folder again and run `.\.venv\Scripts\Activate.ps1` again.
2. Install your app's own libraries (for example from `requirements.txt`), then PyInstaller:
   ```powershell
   python -m pip install -r requirements.txt
   python -m pip install pyinstaller
   ```
   The first line installs every library listed in your app's `requirements.txt` (`-r` means "read the list from this file"). The second installs PyInstaller. `python -m pip` runs the pip that belongs to the active venv.
   - **Went well:** each ends with `Successfully installed` and the names and versions, or `Requirement already satisfied` if it was there already.
   - **`ERROR: Could not open requirements file`:** your project has no `requirements.txt`. Install your app's libraries by name instead (`python -m pip install <library>`), then run the second line.
   - **The window:** keep it open until the prompt comes back. Closing it stops the download.

   For checking what you install, see [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip).
3. Check it worked:
   ```powershell
   python -m PyInstaller --version
   ```
   This prints the installed PyInstaller's version.
   - **Went well:** a version number starting with `6.`, and nothing else.
   - **`No module named PyInstaller`:** the venv isn't active (the prompt doesn't start with `(.venv)`), or step 2 didn't finish. Activate it, and run step 2 again.
   - **The window:** keep it open for Section 3.

Notes:

- **Python version.** PyInstaller 6.22 supports Python 3.8 up to 3.15.
- **`pyinstaller` or `python -m PyInstaller`?** Both work while the venv is active. The `python -m PyInstaller` form (capital **P** and **I**) always uses the copy in the Python you name, which avoids picking up a different install by accident.
- **macOS and Linux:** activate with `source .venv/bin/activate`. The rest is the same.
- **Keep build output out of Git.** Add these lines to `.gitignore`:
  ```
  .venv/
  build/
  dist/
  release/
  ```
  `.gitignore` is a text file in your project's top folder that tells Git which files to leave out. If you have one, right-click it in File Explorer, choose **Open with**, then **Notepad**, and add the lines at the end. If you don't, open Notepad (press the **Windows key**, type `notepad`, press **Enter**), paste the lines, choose **File** ▸ **Save as**, open your project folder, set **Save as type** to **All files (\*.\*)**, type `.gitignore` as the **File name**, and click **Save**.

---

## 3. A Quick One-File Build

For a first try, or a small personal tool, one command is enough:

```powershell
pyinstaller --onefile --windowed app.py
```

| Option | What it does |
|---|---|
| `--onefile` (`-F`) | Builds a single `.exe`. Without it, PyInstaller builds a folder, which is the default (`--onedir`, `-D`). |
| `--windowed` (`-w`, also `--noconsole`) | Doesn't open a console window. Use it for apps with their own window, such as Tkinter apps. Leave it off for command-line tools. |
| `--name MyApp` (`-n`) | Names the `.exe` and the spec file. The default is the script's name. |

Run it in the PowerShell window from Section 2, in your project folder, with `(.venv)` at the start of the prompt. `pyinstaller` is the program, the options are in the table above, and `app.py` is your main script.

- **Went well:** many lines starting `INFO:` scroll past, ending with `Build complete! The results are available in:` and the path of the `dist` folder.
- **`The term 'pyinstaller' is not recognized`:** the venv isn't active, or PyInstaller isn't installed in it (Section 2).
- **An `ERROR:` line and no `Build complete!`:** read that line and the few above it; they usually name the missing file or module. Section 15 lists common causes.
- **The window:** keep it open until the prompt comes back. Closing it stops the build.

PyInstaller creates three things next to your script:

- **`dist\app.exe`** is your app.
- **`build\`** holds temporary files. You can delete it.
- **`app.spec`** records the settings you used. Section 4 explains why it matters.

> **If the windowed app closes without a message,** PyInstaller's docs suggest rebuilding without `--windowed` and running the `.exe` from a terminal, so you can read the error. In PowerShell in your project folder, type `.\dist\app.exe` (your `.exe`'s name) and press **Enter**. The error stays in the window after the app closes.

### One file or one folder?

| | One file (`--onefile`) | One folder (default) |
|---|---|---|
| **What you ship** | A single `.exe` | A folder with the `.exe` and its files |
| **Starting up** | A little slower: it unpacks into a temporary `_MEI…` folder every time it starts | Faster: nothing to unpack |
| **If the app crashes** | The temporary folder can be left behind | Nothing left behind |
| **Inside an installer** | Works, but gains nothing | A natural fit, since the installer copies the whole folder |

A good rule: **one file** for a tool you hand to someone directly, **one folder** for anything you ship with an installer.

---

## 4. Build from a Spec File

The **spec file** is a small Python file that holds every build setting: which script, which data files, which icon, one file or one folder. Building from it means every build is the same, and you can keep it in Git with your code.

1. Create a spec file without building, passing the options you want:
   ```powershell
   pyi-makespec --windowed --name MyApp --icon app.ico app.py
   ```
   This writes `MyApp.spec`. Add `--onefile` if you want a single `.exe`, and `--add-data` for data files (Section 5).
   `pyi-makespec` comes with PyInstaller and writes the spec file only, without building. `--icon app.ico` needs an `app.ico` file in the project folder (5.3 shows how to make one). Run it in the same PowerShell window, with the venv active.
   - **Went well:** a line starting `Wrote` with the path to `MyApp.spec`.
   - **`The term 'pyi-makespec' is not recognized`:** the venv isn't active (Section 2).
   - **The window:** keep it open for step 2.
2. Build from it:
   ```powershell
   python -m PyInstaller MyApp.spec --clean --noconfirm
   ```
   - `--clean` clears PyInstaller's cache and temporary files first, so nothing stale sneaks into the build.
   - `--noconfirm` (`-y`) replaces the old `dist\MyApp` folder without asking, which scripts need.
   - Without `--noconfirm`, PyInstaller warns that the output folder `and ALL ITS CONTENTS will be REMOVED!` and asks `Continue? (y/N)`. Typing `y` and **Enter** replaces it; anything else stops the build.
   - **Went well:** the `INFO:` lines end with `Build complete! The results are available in:` and the path of the `dist` folder. Your app is `dist\MyApp\MyApp.exe`.
   - **An `ERROR:` line and no `Build complete!`:** read that line; a wrong icon or data file path in the spec is a common cause. Section 15 lists others.
   - **The window:** keep it open until the prompt comes back. Closing it stops the build.

When you build from a spec file, PyInstaller **ignores most command-line options**, because the spec already holds them. Only these still apply: `--distpath`, `--workpath`, `--noconfirm`, `--clean`, `--upx-dir` and `--log-level`. To change the icon or data files, edit the spec: in File Explorer, right-click `MyApp.spec`, choose **Open with**, then **Notepad**, make the change, and save with **Ctrl+S**.

> **Don't run `pyinstaller app.py` again** once you've edited the spec. Building from the script writes a fresh spec file over yours. Build from `MyApp.spec` from now on.

A generated spec file is longer than this, but the lines you'll edit look like this (trimmed):

```python
a = Analysis(
    ['app.py'],
    datas=[('assets', 'assets')],
)

exe = EXE(
    pyz,
    a.scripts,
    name='MyApp',
    console=False,
    icon=['app.ico'],
)
```

`console=False` is what `--windowed` turns into. Passing your options to `pyi-makespec` in step 1 is the easiest way to get these lines right, rather than typing them yourself.

---

## 5. Data Files and Icons

### 5.1 Bundling data files

PyInstaller collects your Python code automatically, but not other files such as images, sounds or a default settings file. Add them yourself:

- **On the command line** (or with `pyi-makespec`), the format is `SOURCE:DEST`, where `DEST` is a folder inside the app (`.` means the top level):
  ```powershell
  pyi-makespec --windowed --name MyApp --add-data "assets:assets" app.py
  ```
- **In the spec file**, it's a list of `(source, destination)` pairs:
  ```python
  datas=[('assets', 'assets'), ('config.json', '.')],
  ```

Since PyInstaller 6.0 the separator is a colon (`:`) on every system. Older guides use a semicolon (`;`) on Windows. That still works, but it's discouraged.

### 5.2 Finding them when the app runs

Build paths from the folder your code is in, never from the current working folder. PyInstaller's recommended approach uses `__file__`, which points to the right place both when you run from source and inside the build:

```python
from pathlib import Path

HERE = Path(__file__).resolve().parent

def resource(name):
    return HERE / name

logo = resource("assets/logo.png")
```

In a one-file build, that folder is the temporary `_MEI…` folder, which is deleted when the app closes. **Never save user data next to your code.** Save it to the user's app data folder instead:

```python
import os
from pathlib import Path

DATA_DIR = Path(os.environ["APPDATA"]) / "MyApp"
DATA_DIR.mkdir(parents=True, exist_ok=True)
```

### 5.3 Icons

- **The `.exe` icon:** pass `--icon app.ico`. On Windows, use an `.ico` file. Other image formats are converted automatically if Pillow is installed in the same environment. `--icon NONE` uses Windows' plain default icon.
- **Include several sizes in the `.ico`:** 16, 32, 48 and 256 pixels cover the taskbar, Explorer and the desktop. [Batch Image and 3D Tools](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow#43-make-a-windows-ico-icon) shows how to build one from a PNG with Pillow.
- **The window's own icon** (top left of a Tkinter window) isn't set by `--icon`. Bundle the `.ico` as a data file and set it in code:
  ```python
  root.iconbitmap(resource("assets/app.ico"))
  ```
- **Seeing the old icon after a rebuild?** Windows Explorer caches icons. Copy the `.exe` to a new folder to check it.

---

## 6. Antivirus Warnings and One-File Builds

Antivirus programs sometimes flag PyInstaller apps, especially one-file builds, even when the app is harmless. The usual reasons:

- **A one-file `.exe` unpacks hidden files and runs them.** That's exactly how PyInstaller works, but it's also a pattern some malware uses, so heuristic scanners get suspicious.
- **Every PyInstaller app starts with the same small launcher** (the bootloader). Malware authors use PyInstaller too, so a detection aimed at their app can catch yours.
- **A brand-new, unsigned file has no reputation** with Microsoft Defender or SmartScreen yet.

What helps:

1. **Ship a one-folder build inside an installer** rather than a lone one-file `.exe`. It isn't a guarantee, but it removes the unpack-and-run step.
2. **Keep PyInstaller up to date,** and build in a clean virtual environment.
3. **Sign your files** if you can (Section 12).
4. **Report false positives.** For Microsoft Defender, use the [Microsoft Security Intelligence submission portal](https://www.microsoft.com/en-us/wdsi/filesubmission) and choose **Incorrectly detected as malware/malicious**. Other antivirus vendors have their own forms. The link opens the portal in your web browser; it asks you to sign in with a Microsoft account before you can submit (unsure).
5. **Publish SHA-256 hashes** of your files with each release (Section 13), so people can check they got the file you built.

If a build fails with "access denied" or "file in use" errors, an antivirus scanning the `build` folder can be the cause. Run the build again. Recent PyInstaller versions retry automatically for this.

---

## 7. Test on a Clean Machine

Your own PC is the worst place to test. It has Python, every library, your fonts and your files at their original paths, so a missing data file can go unnoticed. Test somewhere that has none of that:

- **Windows Sandbox** (Windows 11 or 10 **Pro**, **Enterprise** or **Education**; not Home). Turn it on in **Turn Windows features on or off** ▸ **Windows Sandbox**, then restart. Each launch is a fresh copy of Windows, and everything is deleted when you close it. Copy your installer and paste it into the Sandbox window.
  - **To turn it on:** press the **Windows key**, type `Turn Windows features on or off`, and press **Enter**. Tick **Windows Sandbox**, click **OK**, wait for **Windows completed the requested changes.**, then click **Restart now**.
  - **If Windows Sandbox is greyed out,** virtualization is turned off in your PC's firmware (BIOS or UEFI) settings. The key that opens them is shown on screen as the PC starts, and differs by maker. If it isn't in the list at all, your Windows edition is Home.
  - **To start it** after the restart: press the **Windows key**, type `Windows Sandbox`, and press **Enter**. Wait for a Windows desktop to appear inside its window. In File Explorer on your own PC, click your installer and press **Ctrl+C**, then click the Sandbox's desktop and press **Ctrl+V**.
  - **Closing it** asks you to confirm that everything in it will be discarded. Click **OK** (unsure of the button's label).
- **A virtual machine**, or **a second PC** without Python installed.
  - **If you carry the installer over on a USB stick,** eject it before unplugging it, on each PC: in File Explorer, right-click the drive, choose **Eject**, and wait for the **Safe to remove hardware** notice. A **Problem Ejecting** notice means a file on the stick is still open; close it and eject again.

Then check:

1. The installer runs, and the app starts from the **Start menu** shortcut.
   - Double-click the installer. If **Windows protected your PC** appears, click **More info** ▸ **Run anyway** (Section 12). Windows then asks **Do you want to allow this app to make changes to your device?**: **Yes** lets it install to **Program Files**, **No** cancels.
   - With the script from Section 9, the wizard's pages are typically (unsure, they vary by Inno Setup version and settings): **Select Destination Location** (where to install; keep the default), **Select Start Menu Folder** (the shortcut's folder; keep the default), **Ready to Install** (click **Install**), then the last page (click **Finish**).
   - To find the shortcut: press the **Windows key**, type your app's name (`AppName`), and press **Enter**.
2. Every feature that loads a data file, image or icon works.
3. The window and taskbar icons are right.
4. Settings save and load again after restarting the app.
5. The app uninstalls cleanly from **Settings** ▸ **Apps** ▸ **Installed apps**.
   - Press **Windows key + I** to open **Settings**, click **Apps**, then **Installed apps** (on Windows 10, **Apps & features**). Find your app by its `AppName`, click **...** next to it (on Windows 10, click the app), choose **Uninstall**, then **Uninstall** again.
   - The uninstaller asks **Are you sure you want to completely remove My App and all of its components?** (with your app's name): **Yes** removes it, **No** stops. It ends with **My App was successfully removed from your computer.**

---

## 8. Install Inno Setup

Inno Setup comes in two current versions: **Inno Setup 7** (7.1.1, the one its site recommends) and **Inno Setup 6** (6.7.4, still offered). The scripts in this guide work in both.

Steps 1 and 2 run in PowerShell. To open it: press the **Windows key**, type `powershell`, and press **Enter**.

1. Install it with winget, in PowerShell:
   ```powershell
   winget install --id JRSoftware.InnoSetup.7 -e
   ```
   For Inno Setup 6, use the ID `JRSoftware.InnoSetup` instead. Or download the installer from [jrsoftware.org/isdl.php](https://jrsoftware.org/isdl.php).

   `winget install` downloads and installs a program; `--id` names the exact package, and `-e` (exact) matches that ID only.
   - **First time using winget,** it may ask `Do you agree to all the source agreements terms?`: `Y` and **Enter** accepts the package sources' terms and carries on, `N` stops.
   - Windows may ask **Do you want to allow this app to make changes to your device?** (unsure, it depends on the install): **Yes** lets it finish, **No** cancels.
   - **Went well:** `Successfully installed`.
   - **`No package found matching input criteria.`:** the ID is mistyped. Copy it from the command above.
   - **The window:** keep it open for step 2.
   - **If you use the downloaded installer:** open your web browser, type `jrsoftware.org/isdl.php` in the address bar, press **Enter**, and download the installer it recommends. Double-click it in your **Downloads** folder. It asks whether to install for you only or for all users (unsure of the exact wording), then shows the usual setup pages: the license (accept it to go on), the install folder, the Start menu folder, and **Install**. Keeping the defaults is fine.
2. Find the command-line compiler, **`ISCC.exe`**. The installer doesn't add it to your PATH, so you'll call it by its full path. This guide's commands use `C:\Program Files\Inno Setup 7\ISCC.exe`, where a machine-wide 64-bit Inno Setup 7 install is likely to put it (unsure). Inno Setup 6 uses `C:\Program Files (x86)\Inno Setup 6\ISCC.exe`. To find yours:
   ```powershell
   Get-ChildItem "C:\Program Files*\Inno Setup*\ISCC.exe",
     "$env:LOCALAPPDATA\Programs\Inno Setup*\ISCC.exe" -ErrorAction SilentlyContinue |
     Select-Object -ExpandProperty FullName
   ```
   `Get-ChildItem` lists files. Here it looks for `ISCC.exe` in the usual install folders, where `*` matches any text, so `Inno Setup 6` and `Inno Setup 7` both match. `-ErrorAction SilentlyContinue` hides errors for folders that don't exist. The `|` passes what it finds to `Select-Object -ExpandProperty FullName`, which prints just each file's full path. Paste all three lines at once, then press **Enter**.
   - **Went well:** one line per install, each a full path ending in `ISCC.exe`, such as `C:\Program Files\Inno Setup 7\ISCC.exe`. If yours differs from that, select it with the mouse, press **Ctrl+C** to copy it, and paste it over that path wherever this guide shows it (Sections 10 and 14).
   - **Two lines:** both versions are installed. Use the one with `Inno Setup 7` in it.
   - **Nothing printed:** Inno Setup isn't in those folders. Check that step 1 said `Successfully installed`, and open a new PowerShell window to try again.
   - **The window** can be closed afterwards.

### Using it portable

Inno Setup's own installer has a **portable mode**: it installs to a folder of your choice, with no uninstaller and no entry in **Installed apps**. That's handy for a build machine, or for keeping one version alongside another. Run the downloaded installer from PowerShell:

```powershell
.\<innosetup-installer>.exe /PORTABLE=1 /CURRENTUSER /DIR="C:\Tools\InnoSetup"
```

To run it: in File Explorer, open your **Downloads** folder, click in the address bar at the top, type `powershell`, and press **Enter**. Replace `<innosetup-installer>` with the downloaded file's name (type its first letters and press **Tab** to fill in the rest).

- `.\` runs a program from this folder. `/PORTABLE=1` turns on portable mode, `/CURRENTUSER` installs for your account only, so it doesn't need administrator rights, and `/DIR=` sets the folder.
- **Went well:** the setup wizard opens with the folder already filled in. Click through its pages (unsure which ones it shows in portable mode) and **Finish**. Then `C:\Tools\InnoSetup` holds `ISCC.exe`.
- **`The term '.\...' is not recognized`:** the file name is wrong, or the window isn't in your Downloads folder.
- **The window** can be closed once the wizard has finished.

`ISCC.exe` is then at `C:\Tools\InnoSetup\ISCC.exe`. To remove it, delete the folder.

> `/PORTABLE=1` is a feature of Inno Setup's own installer only. It doesn't work on other programs' installers.

---

## 9. Write a Minimal Installer Script

An Inno Setup script is a text file ending in `.iss`. Save this as `installer.iss` in your project folder. It installs everything in `dist\MyApp` and adds a Start menu shortcut:

```ini
; installer.iss
#ifndef MyAppVersion
  #define MyAppVersion "1.0.0"
#endif

[Setup]
AppName=My App
AppVersion={#MyAppVersion}
DefaultDirName={autopf}\My App
DefaultGroupName=My App
OutputBaseFilename=MyApp-Setup-{#MyAppVersion}

[Files]
Source: "dist\MyApp\*"; DestDir: "{app}"; \
  Flags: ignoreversion recursesubdirs createallsubdirs

[Icons]
Name: "{group}\My App"; Filename: "{app}\MyApp.exe"
```

To save it: open Notepad (press the **Windows key**, type `notepad`, press **Enter**), paste the script, choose **File** ▸ **Save as**, open your project folder, set **Save as type** to **All files (\*.\*)** so Notepad doesn't add `.txt`, type `installer.iss` as the **File name**, and click **Save**.

### The [Setup] section

| Line | What it does |
|---|---|
| `AppName` | The name shown in the wizard and in **Installed apps**. Required. |
| `AppVersion` | The version. Required (unless you set `AppVerName`). Here it comes from `MyAppVersion`, so you can set it when compiling (Section 10). |
| `DefaultDirName` | Where it installs. Required. `{autopf}` is **Program Files** for an all-users install, or the user's own programs folder otherwise. |
| `DefaultGroupName` | The Start menu folder name, used by `{group}`. |
| `OutputBaseFilename` | The setup file's name, without `.exe`. The default is `mysetup`. |

The `#ifndef … #endif` lines at the top use Inno Setup's **preprocessor**. They set `MyAppVersion` to `1.0.0` unless you pass a version on the command line.

### The [Files] and [Icons] sections

- **`Source: "dist\MyApp\*"`** takes everything in the one-folder build. Paths are relative to the folder the `.iss` file is in.
  - `recursesubdirs` includes subfolders, and `createallsubdirs` keeps empty ones.
  - `ignoreversion` always replaces the app's files on upgrade. Use it only for your own app's files, never shared system files.
  - The `\` at the end of a line continues it on the next one.
- **For a one-file build,** use `Source: "dist\MyApp.exe"; DestDir: "{app}"` instead.
- **`[Icons]`** makes the Start menu shortcut. `{app}` is the folder the user installed to.

### Useful extras

Add any of these under `[Setup]` (in Notepad, paste them on new lines below `OutputBaseFilename`, change `<your-name>` to yours, and save with **Ctrl+S**):

```ini
AppPublisher=<your-name>
SetupIconFile=assets\app.ico
UninstallDisplayIcon={app}\MyApp.exe
ArchitecturesAllowed=x64compatible
ArchitecturesInstallIn64BitMode=x64compatible
WizardStyle=modern
```

- **`SetupIconFile`** gives the setup `.exe` your icon.
- **`UninstallDisplayIcon`** shows your icon in **Installed apps**.
- **The two `Architectures…` lines** are for 64-bit apps, which most PyInstaller and Electron builds are. They install to `C:\Program Files` rather than `C:\Program Files (x86)`, and stop the installer running on 32-bit Windows. `x64compatible` needs Inno Setup 6.3 or later.
- **`AppId`** (not shown) identifies your app for upgrades. It defaults to `AppName`. If you set it, never change it, or new versions will install alongside old ones instead of upgrading them.

The Inno Setup app's **Script Wizard** can also generate a fuller script for you, with a ready-made `AppId`. To open the app: press the **Windows key**, type `Inno Setup Compiler`, and press **Enter**. Its start window offers to create a new script with the Script Wizard (unsure of the exact wording).

---

## 10. Compile the Installer from the Command Line

1. Run `ISCC.exe` with your script. The `&` lets PowerShell run a program whose path has spaces:
   ```powershell
   & "C:\Program Files\Inno Setup 7\ISCC.exe" installer.iss
   ```
   Run it in PowerShell in your project folder (the folder with `installer.iss`), using your own path to `ISCC.exe` from Section 8.
   - **Went well:** a list of what it's compiling, ending with `Successful compile` and the time taken, then `Resulting Setup program filename is:` and the setup file's path.
   - **`The term '...ISCC.exe' is not recognized`:** the path is wrong. Use the one Section 8's step 2 found.
   - **A line starting `Error on line`:** it names the line in `installer.iss` and the problem. A `Source` path with no files usually means the app isn't built yet (Section 4). Fix it, save, and run it again.
   - **The window:** keep it open until the prompt comes back. Closing it stops the compile.
2. The setup file appears in an `Output` folder next to the script, unless the script sets `OutputDir`.

### Command-line switches

| Switch | What it does | Long form (7.1 and later) |
|---|---|---|
| `/O<folder>` | Puts the setup file in `<folder>`, overriding `OutputDir` | `--output-dir=<folder>` |
| `/F<name>` | Names the setup file (without `.exe`), overriding `OutputBaseFilename` | `--output-filename=<name>` |
| `/D<name>=<value>` | Defines a preprocessor value, like `#define` in the script | `--define=<name>=<value>` |
| `/Q` | Quiet: hides normal messages, but still shows errors | `--quiet` |
| `/Qp` | Quiet, but still shows progress | `--quiet-progress` |

There's no space between a switch and its value. Short switches can start with `/` or `-`, and their case doesn't matter. Inno Setup 7.1 documents them in lowercase with a dash (`-o`, `-f`, `-d`, `-q`), and the older `/` forms still work.

For example, to build version 1.2.0 into a `release` folder:

```powershell
$iscc = "C:\Program Files\Inno Setup 7\ISCC.exe"
& $iscc /DMyAppVersion=1.2.0 /Orelease /FMyApp-Setup-1.2.0 installer.iss
```

The first line stores the compiler's path in `$iscc`, a variable for this window only, so the second line can use it. The switches are from the table above: the version, the `release` folder, and the setup file's name. The output is the same as above, ending with the path in `release`.

If a value contains spaces, quote the whole switch: `"/OC:\My Builds"`.

`ISCC` exits with **0** on success, **1** for bad switches or a fatal error, and **2** if the compile failed. In PowerShell, check `$LASTEXITCODE` after it runs (Section 14 does this): type `$LASTEXITCODE` and press **Enter**, and it prints the number.

> **About `/Q`:** it only hides output, so it's optional. Some sandboxed automation environments, such as AI coding assistants' command sandboxes, block or flag commands that contain `/Q`. If yours does, leave it off.

---

## 11. Ship Updates as a Zip

A zip of the one-folder build gives people a **portable** copy that runs without installing, and a quick way to update: close the app, extract the new zip over the old folder.

1. Make sure the output folder exists:
   ```powershell
   New-Item -ItemType Directory -Force release | Out-Null
   ```
2. Zip the build:
   ```powershell
   Compress-Archive -Force -Path dist\MyApp\* -DestinationPath release\MyApp-1.2.0.zip
   ```

| Part | What it does |
|---|---|
| `-Path dist\MyApp\*` | The `\*` zips the folder's **contents**, so files sit at the top of the zip. Without it (`-Path dist\MyApp`), the zip contains a `MyApp` folder. |
| `-DestinationPath` | The zip to create. `.zip` is added if you leave it off. |
| `-Force` | Replaces the zip if it already exists. Without it, the command stops with an error. |

Run both in PowerShell in your project folder. In step 1, `New-Item -ItemType Directory` makes a folder named `release`, `-Force` means no error if it's there already, and `| Out-Null` hides the line it would print.

- **Went well:** nothing printed. A progress bar may show at the top while it zips, then the prompt comes back, and `release\MyApp-1.2.0.zip` is in the folder.
- **`The path ... either does not exist or is not a valid file system path`:** there's no `dist\MyApp` here. Build the app first (Section 4), or check the window is in your project folder.
- **The window:** keep it open until the prompt comes back, then it can be closed.

Two limits to know about:

- **Hidden files and folders are skipped.**
- **No single file can be over 2 GB.**

For users of the installer, the easiest update is simply a new installer. With the same `AppName` (or `AppId`), it installs over the old version.

---

## 12. Code Signing with SignTool

### What it is, and what it changes

A **code signature** is a digital stamp on a `.exe`. It shows who published the file, and Windows can tell if anyone changed it afterwards. To sign, you need a **code signing certificate**, which proves your identity to Windows:

- from a certificate authority such as DigiCert, Sectigo, GlobalSign or SSL.com, after they check your identity. For a certificate in your company's name (OV or EV), expect the checks to take weeks, not days. Have ready a business phone on a mobile carrier's line, which they call, and a business listing such as a free D-U-N-S number from Dun & Bradstreet, which can itself take a few weeks; or
- from **Artifact Signing** (formerly Trusted Signing), Microsoft's own service, which Microsoft says starts at US$9.99 a month.

A **self-signed** certificate doesn't count: SmartScreen treats it the same as no signature.

What users see, according to Microsoft's SmartScreen documentation:

| Your file | First downloads |
|---|---|
| **Unsigned** | **Windows protected your PC**. Users must click **More info** ▸ **Run anyway**. Workplace PCs may not allow that at all. |
| **Signed** (OV or EV certificate) | Still flagged as unrecognized at first, but your verified publisher name is shown. |
| **Either, after many clean downloads** | The warning stops once the file builds reputation. |

The big difference comes with updates. **Signed files build reputation for your certificate,** so later versions signed with it can avoid the warning. **Unsigned files start from zero with every new version.** EV certificates no longer skip SmartScreen, so they aren't worth paying extra for just for that. On Windows 11, **Smart App Control**, where it's turned on, blocks unsigned files unless they already have a good reputation.

### Signing a file

`signtool.exe` comes with the [Windows SDK](https://developer.microsoft.com/windows/downloads/windows-sdk). It's installed under a path like `C:\Program Files (x86)\Windows Kits\10\bin\<version>\x64\` and isn't on your PATH, so run it by its full path or from that folder:

To install it, open the link in your web browser, download the Windows SDK installer, and run it. On its list of features, **Windows SDK Signing Tools for Desktop Apps** is the one that holds `signtool` (unsure of the installer's other pages).

```cmd
signtool sign /fd SHA256 /tr <timestamp-url> /td SHA256 /a dist\MyApp\MyApp.exe
signtool verify /pa /v dist\MyApp\MyApp.exe
```

| Option | What it does |
|---|---|
| `/fd SHA256` | The file digest algorithm. **Required**: newer SignTool versions fail without it. |
| `/tr <timestamp-url>` | An RFC 3161 timestamp server. Use the URL your certificate provider gives you. |
| `/td SHA256` | The timestamp's digest algorithm. Required with `/tr`. |
| `/a` | Picks the best signing certificate installed on your PC automatically. |
| `/n "<name>"` | Picks a certificate by its subject name instead. |
| `/f <file.pfx>` | Uses a certificate file instead. Avoid typing its password on the command line, where it's saved in your shell history. |
| `verify /pa` | Checks the signature with the standard Windows policy. |

These lines are for **Command Prompt**: in File Explorer, open your project folder, click in the address bar at the top, type `cmd`, and press **Enter**. In place of `signtool`, type its full path in quotes, such as `"C:\Program Files (x86)\Windows Kits\10\bin\<version>\x64\signtool.exe"`, with the highest `<version>` folder you find there. The first line signs the file, and the second checks it.

- **Went well:** `Successfully signed:` and the file's path; then `Successfully verified:` and the path.
- **`SignTool Error: No certificates were found that met all the given criteria.`:** no code signing certificate is installed for your account, or `/n` doesn't match its name.
- **`'signtool' is not recognized as an internal or external command`:** use its full path, as above.
- **The window** can be closed once both lines succeed.

**Always timestamp.** Without a timestamp, the signature becomes invalid when the certificate expires, and Windows treats the file as unsigned.

**Sign in this order:** your app's `.exe` (and any DLLs of your own) first, then build the zip and the installer from the signed files, then sign the setup `.exe` itself. Don't change a file after signing it, or the signature breaks. Inno Setup can also call `signtool` for you while compiling (see its `SignTool` directive).

### Shipping unsigned: the trade-off

Many free and hobby apps ship unsigned. It's a reasonable choice if you weigh it up:

| | Unsigned | Signed |
|---|---|---|
| **Cost** | Free | A yearly certificate, or a monthly signing service |
| **Setup** | None | Identity checks, then a signing step in every release |
| **First run** | **Windows protected your PC**, every new version | A warning with your name at first, fading as reputation builds |
| **Workplaces** | May be blocked entirely | More likely to be allowed |
| **Tampering** | Users can't tell if the file was changed | Windows shows if the file was changed |

If you ship unsigned:

1. **Publish only from one place,** such as your GitHub releases, and link people there.
2. **Tell users what to expect:** the SmartScreen warning, and that **More info** ▸ **Run anyway** is how to continue.
3. **Publish SHA-256 hashes** of every file in the release notes:
   ```powershell
   Get-FileHash release\* -Algorithm SHA256 | Format-Table Hash, Path
   ```
   Run it in PowerShell in your project folder. `Get-FileHash` works out a SHA-256 fingerprint of each file in `release`, and `Format-Table Hash, Path` shows just those two columns.
   - **Went well:** a table with **Hash** and **Path** columns, one row per file, each hash 64 characters. Copy them into your release notes.
   - **Paths cut off with `...`:** widen the window, and run it again.
   - **The window** can be closed afterwards.

---

## 13. Release the Files on GitHub

The GitHub CLI can create a release and upload your files in one command. If you haven't set up `gh` yet, [Publishing to GitHub with the GitHub CLI](https://github.com/ImmuneMoon/Publishing-to-GitHub-with-gh) covers installing it and signing in.

From your project folder:

```powershell
gh release create v1.2.0 release\MyApp-Setup-1.2.0.exe release\MyApp-1.2.0.zip `
  --title "MyApp 1.2.0" --notes-file release-notes.md
```

- **`v1.2.0`** is the tag. If it doesn't exist yet, GitHub creates it from the latest commit on your default branch.
- **The files** after the tag are uploaded as downloads. Each must be under 2 GiB.
- **`--notes-file`** reads the description from a file, which is easier for hash lists. For a one-liner, use `--notes "Bug fixes"` instead.
- Add **`--draft`** to check everything on GitHub before publishing. To publish the draft afterwards, open the address it prints in your browser, sign in to GitHub if asked, click the edit button for the release (unsure of its label), and click **Publish release**.

Open PowerShell in your project folder (in File Explorer, open the folder, click in the address bar, type `powershell`, press **Enter**). The backtick (`` ` ``) at the end of the first line continues the command on the next line, so paste both lines together. `release-notes.md` is a text file you write yourself in the project folder, such as the hashes from Section 12 and a line on what changed; save it from Notepad as in Section 9.

- **Went well:** it uploads the files, then prints the release's web address, `https://github.com/<owner>/<repo>/releases/tag/v1.2.0`. Open it in your browser to see the release on GitHub's website.
- **`To get started with GitHub CLI, please run:  gh auth login`:** `gh` isn't signed in. The guide linked above covers it.
- **A line mentioning `not a git repository`:** the window isn't in your project folder, or the folder isn't a Git repository on GitHub yet.
- **An error naming `release-notes.md`:** that file isn't in the project folder. Make it, and run the command again.
- **The window:** keep it open until the address prints. Closing it stops the upload. Then it can be closed.

Commit your code, `installer.iss` and `MyApp.spec` to Git, but never `build\`, `dist\` or `release\`. Releases are where built files belong.

---

## 14. Putting It Together: a Release Script

Once each step works by hand, a script makes every release the same. Save this as `release.ps1` in your project folder. It expects a one-folder `MyApp.spec` and the `installer.iss` from Section 9:

```powershell
param([Parameter(Mandatory)][string]$Version)
$ErrorActionPreference = "Stop"
$iscc = "C:\Program Files\Inno Setup 7\ISCC.exe"

# 1. Build the app
python -m PyInstaller MyApp.spec --clean --noconfirm
if ($LASTEXITCODE -ne 0) { throw "PyInstaller failed" }

# 2. Build the installer
New-Item -ItemType Directory -Force release | Out-Null
& $iscc "/DMyAppVersion=$Version" /Orelease "/FMyApp-Setup-$Version" installer.iss
if ($LASTEXITCODE -ne 0) { throw "ISCC failed with code $LASTEXITCODE" }

# 3. Zip the portable copy
$zip = "release\MyApp-$Version.zip"
Compress-Archive -Force -Path dist\MyApp\* -DestinationPath $zip

# 4. Print hashes for the release notes
Get-FileHash release\* -Algorithm SHA256 | Format-Table Hash, Path
```

Save it from Notepad as in Section 9, with `release.ps1` as the **File name** and **Save as type** set to **All files (\*.\*)**. Change the `$iscc` line to your own path to `ISCC.exe` from Section 8.

Run it with the venv active:

```powershell
.\release.ps1 -Version 1.2.0
```

Run it in PowerShell in your project folder, with `(.venv)` at the start of the prompt (if not, run `.\.venv\Scripts\Activate.ps1` first). `.\release.ps1` runs the script from this folder, and `-Version 1.2.0` fills in its `$Version`.

- `param(...)` at the top makes `-Version` required. If you leave it off, PowerShell asks `Supply values for the following parameters:` then `Version:`; type the version and press **Enter**.
- `$ErrorActionPreference = "Stop"` and each `throw` stop the script at the first failure, so a broken build is never zipped.
- **Went well:** PyInstaller's `Build complete!`, then ISCC's `Successful compile`, then the table of hashes.
- **`PyInstaller failed`** or **`ISCC failed with code ...`:** scroll up to the first `ERROR:` or `Error on line` above it, and see Section 15.
- **The window:** keep it open until the hashes print. Closing it stops the build.

Then test the installer on a clean machine (Section 7) before running `gh release create` (Section 13). If you sign your files, add `signtool` after step 1 for the app and after step 2 for the installer.

- **For a Node or Electron app,** replace step 1 with your app's own build command, and point `installer.iss` at its output folder.
- **If PowerShell refuses to run the script** ("running scripts is disabled on this system"), allow your own scripts for your account with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
  - `RemoteSigned` lets scripts made on your own PC run, while scripts downloaded from the internet need a signature. `-Scope CurrentUser` changes it for your Windows account only.
  - Windows PowerShell may ask `Do you want to change the execution policy?`, with `[Y] Yes` and `[N] No` among the choices: type `Y` and press **Enter** to change it; `N` (the default) leaves it as it was.
  - **Went well:** the prompt comes back with no error. Run `.\release.ps1` again in the same window.

---

## 15. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| `pyinstaller` **is not recognized** | The venv isn't active, or PyInstaller isn't installed in it | Activate the venv, or run `python -m PyInstaller` (Section 2) |
| The app **closes straight away** with no message | It hit an error, and `--windowed` hides the console | Rebuild without `--windowed` and run it from a terminal (Section 3) |
| **`ModuleNotFoundError`** in the built app | PyInstaller missed a module your code loads indirectly | Install it in the venv. If it's still missing, add it to `hiddenimports` in the spec |
| **`FileNotFoundError`** for an image or data file | The file wasn't bundled, or the code uses a relative path | Add it with `--add-data` or `datas` (5.1), and build paths from `__file__` (5.2) |
| **Changes to the spec are ignored** | You built from `app.py`, which rewrote the spec | Build from `MyApp.spec` (Section 4) |
| User settings **vanish** after closing a one-file app | They were saved in the temporary `_MEI…` folder | Save to `%APPDATA%\MyApp` (5.2) |
| The `.exe` **shows the old icon** | Explorer's icon cache | Copy the `.exe` to a new folder to check (5.3) |
| **Antivirus flags** the `.exe` | One-file unpacking, the shared bootloader, no reputation | Ship one-folder in an installer, sign it, report the false positive (Section 6) |
| Build fails with **access denied** or **file in use** | An antivirus is scanning the build folder | Run the build again (Section 6) |
| **`ISCC` is not recognized** | Inno Setup doesn't add itself to PATH | Use the full path with `&` (Sections 8 and 10) |
| ISCC says **source file does not exist** | The `Source` path is wrong, or the build hasn't run | Paths are relative to the `.iss` file. Build the app first |
| The installer goes to **Program Files (x86)** | 64-bit install mode is off | Add the two `Architectures…` lines (Section 9) |
| A new version **installs alongside** the old one | `AppName` or `AppId` changed | Keep them the same in every version (Section 9) |
| A command with **`/Q` is blocked** by an automation tool | Some sandboxes block that switch | Leave `/Q` off. It only hides output (Section 10) |
| `Compress-Archive` says the **file already exists** | It won't overwrite without `-Force` | Add `-Force` (Section 11) |
| The zip contains an **extra folder level** | `-Path` named the folder, not its contents | Use `-Path dist\MyApp\*` (Section 11) |
| **Windows protected your PC** | The file is unsigned, or new with no reputation | Expected for unsigned apps. See Section 12 |
| `signtool` **errors about the digest algorithm** | `/fd` (or `/td` with `/tr`) is missing | Add `/fd SHA256`, and `/td SHA256` with `/tr` (Section 12) |
| `signtool` **can't find a certificate** | No code signing certificate in your store, or `/n` doesn't match | Check the certificate is installed, or use `/f` with the file |
| **`running scripts is disabled`** | PowerShell's execution policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (Section 14) |

---

## 16. Sources

**PyInstaller**
- [Installing PyInstaller](https://pyinstaller.org/en/stable/installation.html)
- [Using PyInstaller (options)](https://pyinstaller.org/en/stable/usage.html)
- [Using spec files](https://pyinstaller.org/en/stable/spec-files.html)
- [Run-time information (`__file__` and data files)](https://pyinstaller.org/en/stable/runtime-information.html)
- [What PyInstaller does (one-file and one-folder)](https://pyinstaller.org/en/stable/operating-mode.html)
- [When things go wrong](https://pyinstaller.org/en/stable/when-things-go-wrong.html)
- [Changelog](https://pyinstaller.org/en/stable/CHANGES.html)
- [PyInstaller on PyPI (supported Python versions)](https://pypi.org/project/pyinstaller/)

**Inno Setup**
- [Downloads and winget IDs](https://jrsoftware.org/isdl.php)
- [Command-line compiler (ISCC)](https://jrsoftware.org/ishelp/topic_compilercmdline.htm)
- [Preprocessor command-line options (`/D`)](https://jrsoftware.org/ishelp/topic_isppcc.htm)
- [Preprocessor `#ifdef` and `#ifndef`](https://jrsoftware.org/ispphelp/topic_ifdef.htm)
- [Technical notes (`/PORTABLE=1`)](https://jrsoftware.org/ishelp/topic_technotes.htm)
- [Setup command-line parameters (`/DIR`, `/CURRENTUSER`)](https://jrsoftware.org/ishelp/topic_setupcmdline.htm)
- [[Setup] section](https://jrsoftware.org/ishelp/topic_setupsection.htm)
- [[Files] section and flags](https://jrsoftware.org/ishelp/topic_filessection.htm)
- [Constants (`{autopf}`, `{app}`, `{group}`)](https://jrsoftware.org/ishelp/topic_consts.htm)
- [ArchitecturesInstallIn64BitMode](https://jrsoftware.org/ishelp/topic_setup_architecturesinstallin64bitmode.htm)
- [What's new in Inno Setup 7](https://jrsoftware.org/files/is7-whatsnew.htm)
- [What's new in Inno Setup 6](https://jrsoftware.org/files/is6-whatsnew.htm)
- [Example script (Example1.iss)](https://github.com/jrsoftware/issrc/blob/main/Examples/Example1.iss)

**Microsoft**
- [Compress-Archive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.archive/compress-archive)
- [SignTool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool)
- [Time stamping Authenticode signatures](https://learn.microsoft.com/en-us/windows/win32/seccrypto/time-stamping-authenticode-signatures)
- [SmartScreen reputation for Windows app developers](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)
- [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/)
- [Submit a file for malware analysis](https://www.microsoft.com/en-us/wdsi/filesubmission)

**GitHub**
- [`gh release create`](https://cli.github.com/manual/gh_release_create)
- [About releases (file size limits)](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
