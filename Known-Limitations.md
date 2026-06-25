# Known Limitations

## General
*   **DirectX 10/11 Rendering**: By default, One-Core-API uses DirectX Native software rendering. 
    *   To run DX10+ games with hardware acceleration (if supported), you must manually copy all files from `%SystemRoot%\System32\wined3d` into the specific game's installation directory. Failure to do so will result in a black screen or a startup crash.
*   **AVX**: Some modern installers and applications require mandatory AVX support from the OS. While OCA provides an AVX patch (for XP x86 SP3), it cannot emulate hardware instructions if the CPU itself does not support them.
*   **Antivirus Software**: One-Core-API does not officially support any Antivirus (AV) software. Due to the nature of kernel-mode API redirection, third-party AVs will cause system instability. Uninstall all AV software prior to deployment.
*   **Explorer** may crash on **Windows XP RTM** when compatibility settings are applied.
*   **Remote Desktop Connection** (RDC) is known to close unexpectedly on **Server 2003 x86**.
*   **WindowBlinds** may fail to change visual styles correctly.

## Browsers and Communication
*   YouTube playback (also mp3 audio streams) and general rendering are currently broken in **Firefox 131** and newer (ditto for Waterfox G6.6 or higher, Librewolf, Floorp, Zen Browser...). It is strongly recommended to use **Firefox 115 ESR** (supported until August 2026) or **128 ESR**. The only Gecko-engined browser that supports YouTube playback in latest versions are:
    *   r3dfox: for h.264/AAC support, Windows Vista (Service Pack 2) compatibility is required. Otherwise only VP9/AV1 will play
    *   Firefox for Windows 7 (only 32 bit): same requirement as r3dfox. 64 bit version does not support YouTube or mp3 audio streams.
    *   Despite that, multimedia support isn't fully incompatible, allowing to play videos on websites like X/Twitter, Reddit or Bilibili
*   **Opera (v39 – v50)** may require specific command-line parameters to function:
    *   `--disable-gpu` (to prevent black screen rendering).
    *   `--single-process` (to prevent infinite page loading).
*   Recent versions of **Pale Moon** may encounter "Side-by-Side configuration" (SxS) errors. Also newer x64 versions than 33.3.0 won't work due to AVX requirement. Please use custom SSE2 build
*   SeaMonkey, Pale Moon, New Moon and Basilisk on certain setups might render only black screen instead of GUI. 
*   Modern Electron-based installers (e.g., Microsoft Teams, GIMP 3.0 RC2) may crash during the installation phase. Use portable versions where possible.
*   **Tor Browser** has stopped working in recent versions.
*   **Chrome 111+** and **Opera** (all versions after 36) sandbox features are currently non-functional.
*   **Discord 0.30X** is currently crashing due to a regression (Electron version of Discord is too old)
*   **Skype Classic** has no main window on Windows XP SP3 and hang with 50% of CPU
*   **Telegram 6.x** and **WeChat 3.2.1** (on XP x64) are currently not working.

## Development and Tools
*   **Visual Studio Code** may not work when launched in compatibility mode.
*   **DoubleCommander** does not start because `comctl32` requires `comctlext`. (seem fixed)

## Windows Live Essentials
*   **Windows Live Messenger** (2011/2012) causes 50% CPU usage during startup.
*   **Windows Live Mail** is currently non-functional.
*   **Windows Live Movie Maker 2009** does not start on **NT 5.2** due to `msvcr80.dll` manifest errors.

## Other
*   Standard Microsoft installers for ~~.NET 4.6,~~ 4.7, and 4.8 are **not supported**. 
    *   **Solution**: You must use community-repacked versions. Recommended sources include [abbodi1406's repacks](https://github.com/abbodi1406/dotNetFx4xW7) or specialized builds found on technical forums like [WinCert](https://www.wincert.net/forum/topic/13805-microsoft-net-framework-472-full-x86x64-incl-language-packs-by-ricktendo/).
*   One-Core-API **cannot** be integrated into a Windows ISO via nLite. This is due to the use of the "SFXCAB Substitute" toolset, which is incompatible with standard Microsoft hotfix integration methods.
*   The standard installer for **Office 2013** is currently incompatible and will likely crash during deployment.
*   ~~**Steam** requires manual application of "Windows 7" compatibility mode to prevent the **steamwebhelper** from crashing.~~ Fixed in 4.0.8, need more proofs.
    *   Old **Valve** games launched via Steam may crash on **XP** due to **libcef** issues. **UPDATE 25/06** This issue will be fixed in the next canary version.
*   **Windows Media Player 10** will fail to install on **XP x86** after OCA is deployed because it verifies the kernel version. You must install WMP10 before installing OCA.
*   **Adobe Reader DC** is experiencing an installation regression on **XP x64**.
*   **Android emulators** (new versions) and **GameLoop** installer fail to install on all systems.
*   **RG Mechanics** repacks no longer work on **Server 2003** and **XP x64**.
*   Some repack installers may have issues with title bars and special dialog themes.

## Hardware
*   The PAE-enabled version allows for up to 128GB of RAM on x86 systems but is significantly less stable and may cause frequent Blue Screens of Death (BSOD). Use at your own risk.