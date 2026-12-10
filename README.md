# AirGapBackup

AirGapBackup is a defensive cybersecurity tool that manages network isolation for Veeam backup servers on Windows. When a new computer backup meets the disconnection criteria, AirGapBackup sends an email notification and then disables the configured network adapters. It re-enables those adapters before the next scheduled backup.

Keeping the backup server offline between jobs reduces the time ransomware can reach the backup repository over the network. Adapters outside the configuration stay connected. Local processes with sufficient permissions can still modify or delete backup files.

## Prerequisites

- Install the Veeam Backup & Replication Console on the Windows backup server. For Veeam 13, install [PowerShell 7.6](https://aka.ms/powershell). Earlier Veeam versions use Windows PowerShell 5.1.
- AirGapBackup handles computer backup jobs only. VM backup, backup copy, and tape jobs are outside its scope.
- If Remote Desktop uses an adapter that AirGapBackup disables, the session will drop. Before installing, confirm that you can access the server locally or through iLO, iDRAC, or the virtual machine console.
- SMTP notifications use an encrypted connection on port 465.

## Installation

1. Copy the entire project directory to the backup server.
2. In the `veeam-offline` directory, copy `config.example.json` to `config.json` and fill in the settings below.
3. Right-click `veeam-offline\Install.cmd` and choose **Run as administrator**.

| Setting | Description |
| --- | --- |
| `DisableAdapters` | List the adapters to disconnect automatically. Use the exact names shown in Windows Network Connections. |
| `OfflineResults` | Keep `Success` and `Warning`. Only these results can trigger automatic disconnection. |
| `RestoreLeadMinutes` | Number of minutes to reconnect before the next job. The supported range is 5–120. For a job scheduled at 18:00, a value of 30 starts the reconnection window at 17:30. |
| `Mail` | Enter your SMTP server, port 465, account, app password, sender address, and recipients. You can set `FromName` to AirGapBackup. |

Keep `config.json` out of Git and support tickets. It contains SMTP credentials.

The installer copies the desktop application to `C:\ProgramData\VeeamOffline` and enables automatic checks after backups complete. Installation does not disconnect any adapters. Reinstalling preserves the existing `config.json` in the installation directory.

After installation, run `C:\ProgramData\VeeamOffline\Open-Console.cmd` and click **Refresh jobs**. The first refresh takes about a minute. Check that the job count and next run times match the Veeam console.

Run the following commands in an elevated Command Prompt. They set the local Users group permissions on the installation directory to read and execute and grant SYSTEM and local Administrators full control over the configuration file. Reopen the console afterward and confirm that it can still load the job list.

```cmd
icacls C:\ProgramData\VeeamOffline /inheritance:d
icacls C:\ProgramData\VeeamOffline /remove:g *S-1-5-32-545
icacls C:\ProgramData\VeeamOffline /grant:r *S-1-5-32-545:(OI)(CI)(RX)
icacls C:\ProgramData\VeeamOffline\config.json /inheritance:r
icacls C:\ProgramData\VeeamOffline\config.json /grant:r *S-1-5-18:F *S-1-5-32-544:F
```

## Automatic disconnection and reconnection

Manage backup jobs and schedules in Veeam. Schedule changes take effect without reinstalling AirGapBackup.

**Automatic disconnection.** AirGapBackup checks for a newly completed computer backup with a result of `Success` or `Warning`. No jobs can be running, the next scheduled run must be readable, the reconnection window must still be ahead, and automatic disconnection must be active. When all conditions are met, AirGapBackup sends the notification before disabling the configured adapters. If sending fails, the adapters stay enabled and AirGapBackup retries at the next check. Jobs that completed before installation do not trigger disconnection.

**Automatic reconnection.** If the configured adapters are already disabled, AirGapBackup re-enables them immediately when a job is running, the next scheduled run cannot be read, or the current time falls within the reconnection window. The window starts the configured number of minutes before the next scheduled run and ends 30 minutes after that scheduled time. For a job scheduled at 18:00 with a 30-minute lead time, the window is 17:30–18:30. A failed backup or a pause in automatic disconnection does not by itself trigger immediate reconnection. Scheduled reconnection continues while automatic disconnection is paused.

## Console

Run `C:\ProgramData\VeeamOffline\Open-Console.cmd` to open the desktop console. The console does not prompt for a password. Actions such as disconnecting the adapters and stopping automatic checks require Windows administrator privileges.

The browser interface files, `Open-Lite.cmd`, `lite_server.py`, and `index.html`, stay in the project directory. Run `Open-Lite.cmd` from that directory, then open <http://127.0.0.1:8766/>. The browser interface does not prompt for a password. Opening `index.html` directly displays sample data only. Automatic checks continue after you close the browser.

| Button | What it does |
| --- | --- |
| Refresh jobs | Reloads the job list without triggering a disconnection. |
| Connect now | Re-enables the configured network adapters immediately. |
| Save minutes | Saves the reconnection lead time. |
| Pause auto-disconnect | Pauses automatic disconnection for 12 hours. Scheduled reconnection stays active. |
| Resume auto-disconnect | Resumes automatic disconnection. |
| Disconnect | Disables the configured adapters after confirmation. |
| Stop auto-check | Stops automatic checks and scheduled reconnection. |
| Start auto-check | Restarts automatic checks. |

To keep the adapters offline, click **Stop auto-check**, then **Disconnect**. While automatic checks are active, AirGapBackup re-enables the adapters before the next scheduled backup.

To reconnect manually, click **Connect now** from the local or out-of-band console, or run `C:\ProgramData\VeeamOffline\Enable-BackupNetwork.cmd`.

To change adapter or email settings, edit and save `C:\ProgramData\VeeamOffline\config.json` as an administrator.

## Uninstall

1. If the adapters are offline, run `C:\ProgramData\VeeamOffline\Enable-BackupNetwork.cmd` to reconnect them.
2. Run `C:\ProgramData\VeeamOffline\Uninstall-VeeamOfflineHook.ps1` as an administrator to remove the automatic checks.
3. To remove the installation directory, save a copy of the configuration and logs, then delete `C:\ProgramData\VeeamOffline`. The uninstall script does not delete Veeam backups.

## Screenshots

### Overview

![AirGapBackup overview with adapter status and the next reconnection time](docs/screenshots/overview.png)

### Jobs

![Computer backup jobs and recent results](docs/screenshots/jobs.png)

### Offline

![Network adapter controls and reconnection settings](docs/screenshots/offline.png)

### Activity

![Backup, network and automatic check logs](docs/screenshots/activity.png)

### Veeam Backup & Replication

![Corresponding Windows Agent backup jobs in the Veeam console](docs/screenshots/veeam-jobs.png)
