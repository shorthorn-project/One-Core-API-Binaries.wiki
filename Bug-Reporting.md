# Bug Reporting

To ensure the continuous improvement of One-Core-API and facilitate efficient debugging, all technical reports must adhere to the following documentation standards. 

---

> [!IMPORTANT]
> We kindly ask that you submit detailed technical reports via GitHub Issues or our [Official Discord](https://discord.gg/eRcGuFtn6p) instead of posting general complaints. Constructive feedback is vital for the growth of the Windows XP/2003 community and the development of One-Core-API. 
> 
> Thank you for your support.

---

## System Configuration (Hardware/Environment)
Please specify the following parameters regarding the deployment environment:
*   **Environment Type**: Specify if the system is a Physical Machine (Real Hardware) or a Virtual Machine (VM).
*   **Processor (CPU)**: Model and architecture.
*   **Memory (RAM)**: Total capacity and type installed.
*   **Storage Interface**: Specify the disk controller mode: **AHCI, IDE, NVMe, or SCSI**.

## Operating System Configuration
Detailed information about the Windows environment is mandatory:
*   **Windows Edition**: Exact SKU (e.g., Windows XP Professional, Windows Server 2003 Enterprise).
*   **Service Pack**: Specify the installed Service Pack version (e.g., SP2, SP3).
*   **Distribution Type**: Specify if you are using an official Microsoft ISO or a customized build (e.g., **Windows XP Integral Edition**).
*   **Deployment Media**: **Always provide a direct URL/Link to the specific ISO image utilized.**
*   **Update Status**: List all post-Service Pack updates and specify the installation source (e.g., manual, automated update packs).
*   **Installed Software**: Provide a comprehensive list of third-party applications currently installed on the system.

## Reproduction Protocol
Provide a chronological sequence of actions leading to the system failure or BSOD. 
*   **Example**: "System failure occurred after installing One-Core-API Base on Windows XP Integral Edition (with all optional components selected), followed by the installation of a third-party Antivirus solution (e.g., Avast)."

## Memory Dumps
To resolve kernel-level issues, technical artifacts are required:

1.  **Memory Dumps**: 
    *   Configure the system to generate a **Complete Memory Dump**. 
    *   Upload the resulting dump file to a cloud hosting service (e.g., Google Drive, MEGA) and provide the access link in your report.
2.  **Visual Documentation**: 
    *   Capture a high-resolution photo of the Blue Screen of Death (BSOD).
3.  **Boot Configuration**: 
    *   In the event of a spontaneous system restart, access the **Advanced Boot Options** menu by pressing **F8** during the Windows startup sequence. 
    *   Select **"Disable automatic restart on system failure"** to document the specific error code and parameters.