# Installation

This guide provides technical procedures for the deployment and removal of One-Core-API. The project utilizes legacy Windows NT 5.x Hotfix installation technology, ensuring native integration similar to a Service Pack.

## Pre-Installation Requirements
1. Use the latest Service Packs (XP SP3, Server 2003 SP2) and all available POSReady updates.
2. You **must** uninstall any Antivirus (AV) software prior to installation to avoid kernel-level conflicts.
3. Perform a full system backup or create a Restore Point.

## Step-by-Step Installation

1.  Navigate to the [Releases](https://github.com/Shorthorn-project/One-Core-API-Binaries/releases) section and download the `.zip` archive for your target architecture (x86, x86 AVX, x86 PAE, or x64).
    <details>
    <summary>Click to view image</summary>

    ![Download](https://github.com/user-attachments/assets/09322142-2655-47d2-9723-26fe6fb67494)
    </details>

2.  Unzip the archive to a local directory.
    <details>
    <summary>Click to view image</summary>

    ![Extract](https://github.com/user-attachments/assets/7fbba140-5a87-45b3-bec0-a5236a676b04)
    </details>

3.  Open the extracted folder and navigate to the directory corresponding to your system's architecture.
    <details>
    <summary>Click to view image</summary>

    ![Architecture](https://github.com/user-attachments/assets/6bdd8a39-9aac-4ee1-88fd-9fda4db144ea)
    </details>

4.  Double-click `One-Core-API-Pack.exe`.
    <details>
    <summary>Click to view image</summary>

    ![Double Click](https://github.com/user-attachments/assets/e5e03ff2-4de5-475a-bbd8-755df687b187)
    </details>

5.  Follow the prompts: Click **Next**, accept the licence agreement, and proceed.
    <details>
    <summary>Click to view images</summary>

    ![Step 1](https://github.com/user-attachments/assets/2fd62bd9-b1a8-4e1d-8769-92b9bbcf2a6b)
    ![Step 2](https://github.com/user-attachments/assets/ca62c9a2-9995-45cd-929e-b7613f9b389e)
    </details>

6.  Wait for the process to finish and **restart the system** immediately.
    <details>
    <summary>Click to view images</summary>

    ![Wait](https://github.com/user-attachments/assets/06b6fa4c-67dd-4149-9b97-bdee52c60bdb)
    ![Finish](https://github.com/user-attachments/assets/8210f667-5f51-4d36-a4a5-7b5a4f24b278)
    </details>

---

## Uninstallation

To remove One-Core-API, utilize the standard Windows Add/Remove Programs utility:

1.  Open **Control Panel** -> **Add or Remove Programs**.
    <details>
    <summary>Click to view image</summary>

    ![Control Panel](https://github.com/user-attachments/assets/ceaf9dc2-135c-4f6b-8b22-ce5eb3f8d421)
    </details>

2.  Check the **"Show Updates"** box at the top of the window.
    <details>
    <summary>Click to view image</summary>

    ![Show Updates](https://github.com/user-attachments/assets/83bdef02-9704-4e77-a0b0-cba70a4de80a)
    </details>

3.  Locate **One-Core-API Pack** and click **Remove**.
    <details>
    <summary>Click to view image</summary>

    ![Remove Button](https://github.com/user-attachments/assets/2ff6137f-b621-4dff-9516-b45f83c3a013)
    ![Confirmation](https://github.com/user-attachments/assets/c66909ae-2e3a-4871-a320-e60c66210db9)
    </details>

4.  Follow the wizard and restart the system.
    <details>
    <summary>Click to view images</summary>

    ![Uninstall Wizard](https://github.com/user-attachments/assets/71343989-6e16-48b4-982d-173a4b15774d)
    ![Finish Uninstall](https://github.com/user-attachments/assets/b6f06465-786f-4503-b71b-30e9224ad9fc)
    </details>