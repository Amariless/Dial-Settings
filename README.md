<p align="center">
  <img src="docs/banner.png" alt="Dial Settings" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Dial-Settings/releases/latest"><img src="https://img.shields.io/badge/Linux-AppImage_·_.deb_·_.rpm_·_Arch-17161c?style=for-the-badge&labelColor=8fd6c1&logo=linux&logoColor=black" alt="Download for Linux"></a>
  <a href="https://github.com/Amariless/Dial-Settings-source"><img src="https://img.shields.io/badge/Source_code-8fd6c1?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Dial-Settings/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Dial-Settings?label=version&color=8fd6c1" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Dial-Settings/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Dial-Settings.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-KDE_Plasma_6-3d444d" alt="KDE Plasma 6">
</p>

> [!WARNING]
> **Dial Settings is experimental.** It isn't ready to fully replace System Settings, the KDE app: some settings are missing, and others can only be changed there. Keep System Settings installed and use Dial next to it.

## What it is

Dial Settings is another settings window for KDE Plasma 6. It brings together the settings of Plasma, the ones you normally change with commands, and those of projects such as the [Caelestia](https://github.com/caelestia-dots/shell) shell.

It looks for the settings on your own computer and groups them by what they do. One search box covers everything, and every change can be undone.

## Highlights

<table>
<tr>
<td width="50%"><img src="docs/frame.png" alt="The window frame page, with previews and a title bar whose buttons can be dragged"></td>
<td width="50%"><img src="docs/edges.png" alt="Screen edges chosen on a drawing of the screen"></td>
</tr>
<tr>
<td valign="top"><b>See it before you choose it.</b> Previews of themes, and a title bar whose buttons you drag into place.</td>
<td valign="top"><b>Screen edges on a screen.</b> Click the corner you want and pick what happens there.</td>
</tr>
<tr>
<td width="50%"><img src="docs/shortcuts.png" alt="The list of keyboard shortcuts with a filter"></td>
<td width="50%"><img src="docs/colors.png" alt="Color schemes and accent colors"></td>
</tr>
<tr>
<td valign="top"><b>Shortcuts.</b> Filter them, and press the new keys to change one.</td>
<td valign="top"><b>Colors.</b> Every scheme you have installed, and the accent color.</td>
</tr>
<tr>
<td width="50%"><img src="docs/icons.png" alt="Pointer and icon themes with drawings of each one"></td>
<td width="50%"><img src="docs/effects.png" alt="Window effects with their options"></td>
</tr>
<tr>
<td valign="top"><b>Icons and pointers.</b> Shown as they are, not as a list of names.</td>
<td valign="top"><b>Effects.</b> The options of each effect are right below it.</td>
</tr>
<tr>
<td width="50%"><img src="docs/index.png" alt="The title bar page in the black and orange theme"></td>
<td width="50%"><img src="docs/welcome.png" alt="The welcome, with theme, language and title bar"></td>
</tr>
<tr>
<td valign="top"><b>Seven themes for the app.</b> Light, dark, the colors of your system and more. A theme is a short text file.</td>
<td valign="top"><b>Yours to arrange.</b> Rename, move, hide or group settings from the window.</td>
</tr>
</table>

<details>
<summary><b>Is it safe to change things with it?</b></summary>
<br>

- Before each change it saves what was there, and afterwards it reads the value back.
- Everything can be undone, also from a text console with `dial undo`.
- A change that could leave you without a screen goes back by itself in 15 seconds unless you confirm it.
- If your version of KDE keeps a setting in another way, that setting is shown locked, with the reason and a button that opens KDE's own page.
- It never runs as administrator. Those settings are shown, and changed in KDE.

Its settings were changed and undone one by one on Plasma 6.3 (Debian 13) and 6.8 (Fedora 44 and openSUSE Tumbleweed), in containers. Services, wallpapers and two virtual screens were tested there too. Real monitors, laptop batteries and suspending the computer were not, so be a little more careful with those.

</details>

<details>
<summary><b>Adding the settings of another program</b></summary>
<br>

A setting is described in a short text file. You can write it yourself, or copy the guide from the window, give it to an AI assistant and paste the answer. Before adding anything, Dial Settings lists the files it would change and the commands it would run.

</details>

<details>
<summary><b>From a terminal</b></summary>
<br>

| Command | Action |
|---|---|
| `dial search cursor` | Find settings |
| `dial get kde.kwin/Windows.AutoRaise` | Read one |
| `dial set kde.kwin/Windows.AutoRaise true` | Change it |
| `dial undo` | Undo the last change |
| `dial --at appearance` | Open the window on a page |

</details>

<details>
<summary><b>Privacy</b></summary>
<br>

Your settings and the history of changes stay on your computer. Once a day the app asks GitHub whether there is a new version, and you can turn that off. It sends nothing else.

</details>

## Speed

<div align="center">

| | |
|:---|---:|
| Open, until everything is drawn | about 0.3 s |
| Memory of its own | about 60 MB |
| Processor use while idle | none |

</div>

Measured on a Ryzen 7 8700F with CachyOS. A slower computer will give higher figures. The window is drawn without the graphics card, so it also opens in virtual machines.

<details>
<summary><b>What's new in 1.0.3</b></summary>
<br>

- The corners of the window are round and clean, without black tips.

</details>

<details>
<summary><b>What's new in 1.0.2</b></summary>
<br>

- Searching and changing pages take about half the processor time.
- Programs that only read a settings file no longer wake Dial up.
- Caelestia 3.0: the dock's options and the section titles are back, with more than 30 lists of choices that were missing.
- The program is smaller.

</details>

<details>
<summary><b>What's new in 1.0.1</b></summary>
<br>

- A change that can't be written to the history goes back instead of staying without a way to undo it.
- A power failure in the middle of a change no longer hides the older history.
- A risky change that nobody confirmed is tried again if going back failed, and the time to answer starts after you type your password.
- Several changes made together ask for confirmation if one of them is risky.
- The wallpaper of a new Plasma can be undone, and plain colors come back as they were.
- Dial no longer waits forever for a program that doesn't answer.
- Values changed by other programs are read again when you come back to the window.
- With the disk full, no empty copies are left behind.
- Settings files that are links keep their link, even if the file doesn't exist yet.
- It tells you when a tool says yes but nothing changes.

</details>

## Download

It needs **KDE Plasma 6** and a 64-bit PC. On Plasma 5 it opens and explains itself, but changes nothing of KDE.

Open the [latest release](https://github.com/Amariless/Dial-Settings/releases/latest) and pick the file for your system:

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Debian 13, recent Kubuntu, KDE neon** | `dial-settings_1.0.3_amd64.deb` | `sudo apt install ./dial-settings_1.0.3_amd64.deb` |
| **Fedora** | `dial-settings-1.0.3-1.x86_64.rpm` | `sudo dnf install ./dial-settings-1.0.3-1.x86_64.rpm` |
| **openSUSE** | `dial-settings-1.0.3-1.x86_64.rpm` | `sudo zypper install --allow-unsigned-rpm ./dial-settings-1.0.3-1.x86_64.rpm` |
| **Arch, CachyOS, EndeavourOS** | `dial-settings-bin-1.0.3-1-x86_64.pkg.tar.zst` | `sudo pacman -U dial-settings-bin-1.0.3-1-x86_64.pkg.tar.zst` |
| **Any other Linux with KDE** | `Dial-Settings-x86_64.AppImage` | Make it executable (`chmod +x`) and open it. |

</div>

A small notice inside the window tells you when there is a new version.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Dial-Settings/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-8fd6c1?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Dial-Settings/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-8fd6c1?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Dial-Settings/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-8fd6c1?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Dial-Settings-source](https://github.com/Amariless/Dial-Settings-source)**, under the MIT license. The window is made with [Slint](https://slint.dev). This is an independent project, not made or endorsed by KDE.

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
</tr>
</table>
</div>
