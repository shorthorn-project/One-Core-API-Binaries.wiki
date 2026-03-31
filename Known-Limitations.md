# Known Limitations

## General
*   **DirectX 10/11 Rendering**: By default, One-Core-API uses DirectX Native software rendering. 
    *   To run DX10+ games with hardware acceleration (if supported), you must manually copy all files from `%SystemRoot%\System32\wined3d` into the specific game's installation directory. Failure to do so will result in a black screen or a startup crash.
*   **AVX**: Some modern installers and applications require mandatory AVX support from the OS. While OCA provides an AVX patch (for XP x86 SP3), it cannot emulate hardware instructions if the CPU itself does not support them.
*   **Antivirus Software**: One-Core-API does not officially support any Antivirus (AV) software. Due to the nature of kernel-mode API redirection, third-party AVs will cause system instability. Uninstall all AV software prior to deployment.

## Browsers
*   YouTube playback and general rendering are currently broken in **Firefox 131** and newer. It is strongly recommended to use **Firefox 115 ESR** or **128 ESR**.
*   **Opera (v39 – v50)**: These versions may require specific command-line parameters to function:
    *   `--disable-gpu` (to prevent black screen rendering).
    *   `--single-process` (to prevent infinite page loading).
*   Recent versions of **Pale Moon** may encounter "Side-by-Side configuration" (SxS) errors.
*   Modern Electron-based installers (e.g., Microsoft Teams, GIMP 3.0 RC2) may crash during the installation phase. Use portable versions where possible.

## Other
*   **.NET Framework 4.7+**: Standard Microsoft installers for ~~.NET 4.6,~~ 4.7, and 4.8 are **not supported**. 
    *   **Solution**: You must use community-repacked versions. Recommended sources include [abbodi1406's repacks](https://github.com/abbodi1406/dotNetFx4xW7) or specialized builds found on technical forums like [WinCert](https://www.wincert.net/forum/topic/13805-microsoft-net-framework-472-full-x86x64-incl-language-packs-by-ricktendo/).
*   **nLite Integration**: One-Core-API packages **cannot** be integrated into a Windows ISO via nLite. This is due to the use of the "SFXCAB Substitute" toolset, which is incompatible with standard Microsoft hotfix integration methods.
*   **Office 2013**: The standard installer for Office 2013 is currently incompatible and will likely crash during deployment.
*   **Steam**: Requires manual application of "Windows 7" compatibility mode to prevent the `steamwebhelper` from crashing. See the [[Application Compatibility]] page for details.

## Hardware
*   **PAE Version (x86)**: The PAE-enabled version allows for up to 128GB of RAM on x86 systems but is significantly less stable and may cause frequent Blue Screens of Death (BSOD). Use at your own risk.