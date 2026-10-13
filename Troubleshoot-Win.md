# Troubleshoot – Windows

## Table of Contents <!-- omit from toc -->

1. [Windows in S Mode](#windows-in-s-mode)
2. [WinGet Package Manager](#winget-package-manager)
3. [Working Notes](#working-notes)

Another restriction can come from manufacturer default settings, such as [Windows S Mode](https://support.microsoft.com/en-us/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq).

## Windows in S Mode

### {{Section Heading}}

**Problem Statement**. When attempting to launch a command-line interface (CLI)—such as Windows Terminal, PowerShell, or a Command Prompt—the application fails to open or is explicitly blocked by the operating system.

**Expected Behavior**. A terminal window opens successfully, displaying a static text prompt against a black or blue background, ready for user input.

**Observed Behavior** (Symptoms). The system prevents execution. You encounter one of the following three system responses:

* **App Block Notification**. A modal dialog window disrupts the screen with a message similar to the following:

    ```text
    For security and performance, this mode of Windows only runs verified apps from the Store
    This helps protect your PC and keep it running smoothly.
    ```

* **OS Restriction Error**. A standard system alert banner displays a message similar to the following:

    ```text
    This app cannot run on your PC
    To find apps for this PC, grant permission or check the Microsoft Store.
    ```

* **Silent Process Termination**. The terminal window flashes on the screen for a fraction of a second and immediately closes with no error message, or nothing appears to happen at all.

**Root Cause Analysis**. Your device may be operating in **Windows S Mode**. This is a restrictive security configuration that hard-blocks all local command-line shells, script execution, and unverified developer tools to prevent unauthorized system modifications.

### Verification: Check for S Mode

Follow these steps to confirm if your device is running in S Mode.

1. **Open the Run dialog box**. On your keyboard, press the **Windows (⊞)** + **R** keys at the same time. A small **Run** window should appear in the bottom-left corner of your screen.

1. **Navigate to System Specifications**. In the **Run** window, type `ms-settings:about` and press **Enter** (or click **OK**). This bypasses menus and directly opens the **Windows System > About** settings page.

1. **Locate Windows info**. In **System > About** window, scroll down the page until you find the **Windows info** section.
*Note. If the details are hidden, click the small dropdown arrow on the right side of the row to expand it*

1. **Verify your Windows Edition**. Look closely at the **Edition** line item. Your system status determines your next step:
   * **Scenario A**: "S mode" is NOT listed.
     * *Examples*: "Windows 10 Home" or "Windows 11 Pro"
     * *Meaning*: Your PC is running standard Windows. S Mode is not causing your terminal issues.
     * *Action*: Continue with troubleshooting or contact the [IT Service Desk](https://snhu.service-now.com/sp).

   * **Scenario B**: "S mode" IS listed
     * *Examples*: "Windows 10 Pro in S Mode" or "Windows 11 Home in S Mode"
     * *Meaning*: Your PC is locked down by S Mode, confirming the root cause of the blocked terminal.
     * *Action*: See [Options for S Mode](#options-for-s-mode).

### Options for S Mode

#### Stay in S Mode

* **Stay in S mode** and use course virtual infrastructure.

#### Switch out of S Mode

* **Switch out of S mode** and install the SCE. [How?](https://support.microsoft.com/windows/experience/platform-variants/switching-out-of-s-mode-in-windows)

## WinGet Package Manager

### Symptoms of WinGet Problems

### Install or Repair WinGet

## Working Notes

### Check for S Mode

Before setting up the course IDE on Windows, we must verify that your computer's security permissions allow you to run software developer tools. It is common for users of computers owned by others to have restricted account privileges.  This simple 5-second test will determine if your machine can support local setup of the course IDE, or if you should bypass it and use just the Codio Virtual Desktop (CVD) option.

1. On your keyboard, press the **Windows (⊞)** + **R** keys at the same time to open the **Run** dialog box.

1. Type `ms-settings:about` and press **Enter** or click **OK**.

1. In the **System > About** window, scroll down to find **Windows info**. You may need to expand it.

1. Review the **Edition** line.
   * **No `S Mode`**

```text
WindowsProductName WindowsVersion OsBuildNumber
------------------ -------------- -------------
Windows 11 Pro     24H2           26100
```

1. On your keyboard, press the **Windows (⊞)** + **R** keys at the same time to open the **Run** dialog box.

2. Type `cmd` into the box and press **Enter**.

3. Observe what happens on your screen:

   * **GO**: A terminal window opens and shows a blinking cursor after the command prompt. Your computer's operating system likely allows local command-line tools.
   **Recommendation**: Continue with local setup of the course IDE.

   > *Note*. This test only confirms that command-line tools can open. **Step 4: Install the Course IDE** also requires an administrator account. If you cannot approve an administrator prompt when you reach Step 4, use the CVD instead.

   <!--SME TODO: Add screenshots for GO.-->

   * **NO GO**: An error popup appears, or the window immediately closes. Your computer's operating system or employer-managed security policy blocks local command-line tools. You will not be able to install or run the course IDE locally unless you resolve these issues.
   **Recommendation**: Use just the CVD. Go to the [Codio README.md](../../codio/README.md) to configure the CVD, if you have not done so already. Otherwise, return to the main [README.md](../../README.md) to complete any outstanding tasks.

   <!--SME TODO: Add screenshots for NOGO.-->

   <!--SME TODO: Add link(s) to remedial instructions for NOGO when they are developed. For example, disable Windows S Mode, -->
