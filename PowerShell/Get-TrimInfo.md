
# How to Retrieve SSD TRIM History and Scheduled Task Configuration

## Overview

The following instructions explain how to open an elevated PowerShell window and execute the `Get-TrimInfo.ps1` script directly from GitHub.

The script retrieves historical SSD ReTrim operation timestamps and exports the Windows scheduled task configuration responsible for automatic drive optimization.

## Prerequisites

- Windows 10 or Windows 11.
- Windows PowerShell or PowerShell 7.
- Administrative privileges.
- An active internet connection.
- Access to GitHub.

## Step 1 – Open an Elevated PowerShell Window

1. Click the Windows **Start** button.
2. Type **PowerShell** in the search field.
3. Right-click **Windows PowerShell** or **PowerShell** in the search results.
4. Select **Run as administrator**.
5. When the User Account Control (UAC) prompt appears, click **Yes**.
6. Verify that the PowerShell window title begins with **Administrator**.

## Step 2 – Download and Execute the PowerShell Script

Copy the following PowerShell command:

```powershell
Invoke-RestMethod 'https://raw.githubusercontent.com/s0nt3k/Scripts/refs/heads/main/PowerShell/Get-TrimInfo.ps1' | Invoke-Expression
```

1. Paste the command into the elevated PowerShell window.
2. Press **Enter** to execute the command.
3. Wait for the script to complete.
4. Review the output for any warnings or errors.

## Step 3 – Locate the Generated Reports

Upon successful execution, the script will export the following reports to the current user's desktop:

| Filename | Description |
| --- | --- |
| `SSD-TRIM-History.csv` | Historical timestamps and event information for recorded successful SSD ReTrim operations. |
| `SSD-Trim-ScheduledTask.txt` | Windows ScheduledDefrag task configuration, triggers, actions, execution information, maintenance settings, and complete XML configuration. |

## Step 4 – Review the Generated Reports

1. Navigate to the Windows desktop.
2. Open `SSD-TRIM-History.csv` using Microsoft Excel or another compatible CSV application.
3. Open `SSD-Trim-ScheduledTask.txt` using Notepad or another text editor.
4. Review the reports for the SSD optimization history and scheduled maintenance configuration.

## Security Considerations

The command downloads and executes PowerShell code directly from GitHub without saving a local copy of the script.

Only execute remote scripts from trusted sources. Review the source code before executing it with administrative privileges.

### PowerShell Script Source

[View Get-TrimInfo.ps1 on GitHub](https://github.com/s0nt3k/Scripts/blob/main/PowerShell/Get-TrimInfo.ps1)

## Additional Information

- The script does not modify Windows settings.
- The script does not initiate an SSD TRIM operation.
- The script does not modify the Windows scheduled task configuration.
- Existing reports with identical filenames may be overwritten.
- Historical TRIM information is limited to events retained in the Windows Application Event Log.
- The report records ReTrim optimization events rather than every individual TRIM command issued to the SSD during normal operation.
- Successful report generation depends on the availability of the required event logs and scheduled task.
