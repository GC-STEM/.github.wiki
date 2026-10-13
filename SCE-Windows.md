# SCE Setup – Windows

This document provides step-by-step instructions for installing the STEM Computing Environment (SCE) on your local Windows computer. Complete the steps listed in the **Table of Contents** in order. Do not skip any steps.

## Table of Contents <!-- omit from toc -->

1. [Meet system requirements](#meet-system-requirements)
2. [Prepare your computer](#prepare-your-computer)
3. [Step-by-Step](#step-by-step)
4. [Quick Install](#quick-install)
5. [Troubleshooting](#troubleshooting)

## Meet system requirements

1. **Windows Edition**. Windows 10 or 11, any edition **not "in S Mode"**. [What's this?](https://support.microsoft.com/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq) [How to check?](https://github.com/GC-STEM/cs-core/wiki/Troubleshoot-Win#verification-check-for-s-mode) [How to fix?](https://support.microsoft.com/en-us/windows/experience/platform-variants/switching-out-of-s-mode-in-windows)

1. **Administrator privileges**. [What's this?]() [How to check?]() [How to fix?]().

1. **Windows OS build**. **17763** or later. [What's this?]() [How to check?]() [How to fix?]().

1. **WinGet installed**. [What's this?](https://learn.microsoft.com/windows/package-manager/) [How to check?]() [How to fix?]()

## Prepare your computer

{{Why?}}

1. **Update the operating system**. [How?](https://support.microsoft.com/windows/deployment/updates-lifecycle/install-windows-updates)

1. **Restart the computer**. [How?](https://support.microsoft.com/windows/restart-reboot-your-pc-110262aa-fc79-1c33-7b00-c140ae3a6dac)

1. **Create a restore point** and label it, `Before WinGet upgrades`. [How?](https://support.microsoft.com/windows/experience/backup-recovery/system-protection)

1. **Open a terminal window**.
   1. On your keyboard, hold down the **Windows (⊞)** key and press the **X** key.
   1. Select **Terminal** or **PowerShell** from the popup menu.

1. **Verify WinGet**. [What's this?](https://learn.microsoft.com/windows/package-manager/).
   Copy and paste the following command into the terminal and press **Enter**.

   ```powershell
   winget -v
   ```

   **Expected Output**: A version number beginning with `v`, such as `v1.29.380`. Your version number will be different from the example. **A different version number is normal and does not indicate an error**. The key indicator of success is that WinGet displays a version number. If it does, continue to the next step.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Update WinGet sources**. Copy and paste the following command block into the terminal and press **Enter**. [What's this?](https://learn.microsoft.com/windows/package-manager/winget/source)

   ```powershell
   winget source update
   ```

   **Expected Output**: You should see messages indicating that all sources are being updated followed by **`Done`** for each source. Key indicator of success is that each source shows as **Done**.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Update installed packages**. Copy and paste the following command block into the terminal and press **Enter**. [What is this?](https://learn.microsoft.com/windows/package-manager/winget/upgrade)

   ```powershell
   winget upgrade -r -u --accept-source-agreements --accept-package-agreements
   ```

   **Expected Output**: You should see messages indicating that {{...}}. Your output may vary. Key indicator of success is {{...}}. *Note*. Some updates may require a restart to complete. **This is normal and does not indicate an error**.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Restart the computer**. [How?](https://support.microsoft.com/windows/restart-reboot-your-pc-110262aa-fc79-1c33-7b00-c140ae3a6dac)

1. **Create another restore point** and label it, `Before STEM compute environment install`. [How?](https://support.microsoft.com/windows/experience/backup-recovery/system-protection)

## Step-by-Step

1. **Open a terminal window**.
   1. On your keyboard, hold down the **Windows (⊞)** key and press the **X** key.
   1. Select **Terminal (Admin)** or **PowerShell (Admin)** from the popup menu.

1. **Install Git**. Copy and paste the following command block into the terminal and press **Enter**. [What is this?](https://git-scm.com/)

   ```powershell
   winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
   ```

   **Expected Output**: You should see messages indicating that {{...}}. Your output may vary. Key indicator of success is {{...}}.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Install GitHub CLI**. Copy and paste the following command block into the terminal and press **Enter**. [What is this?](https://cli.github.com/)

   ```powershell
   winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements
   ```

   **Expected Output**: You should see messages indicating that {{...}}. Your output may vary. Key indicator of success is {{...}}.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Install Python 3**. Copy and paste the following command block into the terminal and press **Enter**. [What is this?](https://www.python.org/)

   ```powershell
   winget install --id Python.Python.3.12 -e --source winget --accept-source-agreements --accept-package-agreements
   ```

   **Expected Output**: You should see messages indicating that {{...}}. Your output may vary. Key indicator of success is {{...}}.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Install VS Code**. Copy and paste the following command block into the terminal and press **Enter**. [What is this?](https://www.python.org/)

   ```powershell
   winget install --id Microsoft.VisualStudioCode -e --source winget --accept-source-agreements --accept-package-agreements
   ```

   **Expected Output**: You should see messages indicating that {{...}}. Your output may vary. Key indicator of success is {{...}}.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

## Quick Install

1. **Open a terminal window**.
   1. On your keyboard, hold down the **Windows (⊞)** key and press the **X** key.
   1. Select **Terminal (Admin)** or **PowerShell (Admin)** from the popup menu.

1. **Verify WinGet**. [What's this?](https://learn.microsoft.com/windows/package-manager/).
   Copy and paste the following command into the terminal and press **Enter**.

   ```powershell
   winget -v
   ```

   **Expected Output**: A version number in the format `v1.x.x`. The key indicator of success is that WinGet displays a version number. If it does, continue to the next step.

   If the command does not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Install the STEM computing tools**. Copy and paste the following command block into the terminal and press **Enter** to run the commands.

   ```powershell
   winget source update
   winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
   winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements
   winget install --id Python.Python.3.12 -e --source winget --accept-source-agreements --accept-package-agreements
   winget install --id Microsoft.VisualStudioCode -e --source winget --accept-source-agreements --accept-package-agreements
   ```

   **Expected Output**: You should see messages indicating that package sources were updated and required applications were installed, updated, or are already installed. Your output may vary. The key indicator of success is that each command completes without errors.

   If the commands do not display the expected output, follow [CLI troubleshooting procedures](#understand-basic-cli-troubleshooting). Do **NOT** continue with the remaining setup tasks until this command produces the expected output.

1. **Restart the computer**. [How?](https://support.microsoft.com/windows/restart-reboot-your-pc-110262aa-fc79-1c33-7b00-c140ae3a6dac)

## Troubleshooting


### Check Windows version

1. **Verb Object**. [What's this?]()

   **Procedure**. Type, or copy and paste, the following command into the terminal and press **Enter**.

   ```powershell
   command block
   ```

   **Expected Output**.

   **Troubleshooting**.
