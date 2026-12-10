# AirGapBackup

AirGapBackup automates network isolation for Windows servers running Veeam Backup & Replication. When a computer backup job finishes with `Success` or `Warning` and meets the disconnection conditions below, AirGapBackup sends a notification if email is enabled, then disables the server’s physical network adapters. It reconnects the adapters before the next scheduled backup.

Disconnecting the server between backup jobs reduces the time the backup repository is exposed to ransomware over the network. Virtual adapters, including tunnels and Hyper-V switches, remain enabled. AirGapBackup also disables physical management adapters that Windows lists as hardware adapters. Local processes with sufficient permissions can still modify or delete backup files.

## Prerequisites

- Install the Veeam Backup & Replication console on the backup server.
- For Veeam 13, AirGapBackup uses PowerShell 7.6.11 from the `PowerShell` folder next to `veeam-offline`. The installer copies that folder to `\VeeamOffline\PowerShell`, and the scheduled tasks run that copy.
- For older Veeam installations that use the Windows PowerShell snap-in, AirGapBackup runs on Windows PowerShell 5.1.
- AirGapBackup handles computer backup jobs only, including Windows and Linux agent jobs. VM backup, backup copy, and tape jobs are outside its scope.
- Disabling the hardware adapters interrupts Remote Desktop and remote PowerShell sessions. Before installing, verify that you can access the server locally or through an independent management console such as iLO, iDRAC, or the virtual machine console.
- SMTP uses implicit TLS. The example configuration uses port 465.

## Installation

1. Copy this project to the backup server. Leave the `PowerShell` folder next to `veeam-offline`.
2. In `veeam-offline`, copy `config.example.json` to `config.json` and fill in the mail settings.
3. Right-click `veeam-offline\Install.cmd` and choose **Run as administrator**.

| Setting | Description |
| --- | --- |
| `OfflineResults` | Results that can disconnect the adapters. Keep `Success` and `Warning`. |
| `RestoreLeadMinutes` | How many minutes before the next run the adapters come back. The console accepts 5–120. For a job scheduled at 18:00, a 30-minute lead reconnects the adapters at 17:30. |
| `Mail` | `Enabled`, SMTP host, port, account, app password, sender, `FromName`, and recipients. The example uses port 465 and the sender name AirGapBackup. |

`config.json` holds the SMTP app password. Keep this file out of version control and support tickets.

The installer copies the program to `\VeeamOffline`, registers the scheduled task `VeeamOfflineAfterBackup`, and attaches `After-Backup-Offline.cmd` as the post-job command on computer backup jobs that do not already have another post command. Windows agent policies cannot run a backup-server script. The scheduled task still watches those jobs from their sessions. Installation does not disable any adapter. The installer preserves any existing `config.json` in the installation directory.

After installation, run `\VeeamOffline\Open-Console.cmd` and click **Refresh jobs**. The first read can take about 90 seconds. Check that the job count and next run times match the Veeam console.

## Automatic disconnection and reconnection

Manage jobs and schedules in Veeam. AirGapBackup picks up changes on the next check, without a reinstall.

`VeeamOfflineAfterBackup` starts every 2 minutes. After Veeam loads, that process checks again for about 11 minutes: every 20 seconds near a backup, and every 60 seconds otherwise. A second copy does not start while one is running. A separate task, `VeeamOfflineWake`, runs once at the reconnect time.

**Automatic disconnection.** A newly finished computer backup disconnects the hardware adapters only when all of these are true:

- The result is `Success` or `Warning`.
- No computer backup job is still running.
- The same check has no `Failed` result. One failure leaves the adapters connected so Veeam can retry, and the email says they stayed connected.
- AirGapBackup can read the next run time for every enabled time-based schedule it monitors.
- The current time is outside the reconnection window. This window runs from `RestoreLeadMinutes` before the next run until 30 minutes after that scheduled time. For a job at 18:00 with a 30-minute lead, the window is 17:30–18:30.
- Automatic disconnection is active.

With mail enabled, AirGapBackup sends the email first and disables the adapters only after SMTP accepts it. If SMTP does not accept the message, the adapters stay connected and the next check tries again. The email summarizes the job name, start and end times, duration, result, and disconnection time. The reconnect time is written to the local log. With `Mail.Enabled` set to false, that mail step is skipped and a qualifying backup can still disable the adapters.

On the first check, AirGapBackup records sessions that ended more than 10 minutes earlier without using them to trigger a disconnection.

**Automatic reconnection.** While the hardware adapters are disabled, AirGapBackup enables them when a job is running, an enabled schedule has no readable next run, or the current time is inside the reconnection window. `VeeamOfflineWake` also runs at the reconnect time, which is the next run minus `RestoreLeadMinutes`. A failed backup does not by itself turn the adapters back on. Scheduled reconnection continues while automatic disconnection is paused.

**Pause.** **Pause auto-disconnect** writes `VeeamOffline\DISARM` with the operator, the reason, and an expiry 12 hours later. A finished backup stays connected until the pause ends. The next check after the expiry deletes the file. **Resume auto-disconnect**, or deleting the file, ends the pause sooner. The pause, the expiry, and the resume are written to the Windows event log.

## Console

Run `\VeeamOffline\Open-Console.cmd` for the desktop console. It does not ask for a password. **Disconnect** and **Start auto-check** / **Stop auto-check** require a Windows administrator. **Refresh jobs**, **Connect now**, **Save minutes**, and **Pause auto-disconnect** do not.

The browser console uses three files in the project directory (`Open-Lite.cmd`, `lite_server.py`, and `index.html`). Run `Open-Lite.cmd` there, then open <http://127.0.0.1:8766/>. It does not ask for a password. Opening `index.html` directly displays sample data. In this mode, the controls leave the adapters unchanged. **Disconnect** and **Start auto-check** / **Stop auto-check** need that server process to be running as administrator. Closing the browser leaves the scheduled checks running.

| Button | What it does |
| --- | --- |
| Refresh jobs | Reloads the job list. It leaves the adapters unchanged. |
| Connect now | Enables the hardware adapters. |
| Save minutes | Saves `RestoreLeadMinutes`. The desktop console and the browser accept 5–120. |
| Pause auto-disconnect | Pauses automatic disconnection for 12 hours. Scheduled reconnection stays active. |
| Resume auto-disconnect | Clears the pause. |
| Disconnect | Disables the hardware adapters after confirmation. |
| Stop auto-check | Disables `VeeamOfflineAfterBackup` and `VeeamOfflineWake`, and stops a check that is already running. |
| Start auto-check | Enables the scheduled task and runs it once. |
| Open log | On the desktop console, opens `\VeeamOffline\logs`. |

To leave the adapters offline, click **Stop auto-check**, then **Disconnect**. While automatic checks are active, AirGapBackup enables the adapters before the next scheduled backup. If the reconnection window is already open, the next check enables them again.

To reconnect by hand, use the server keyboard or the out-of-band console and click **Connect now**, or run `\VeeamOffline\Enable-BackupNetwork.cmd`. Reconnection completes when at least one listed adapter reports `Up`. An unplugged adapter may continue to report `Disconnected`. The check waits up to about 45 seconds.

Change the lead time in the console. Change mail in `\VeeamOffline\config.json` with an elevated editor. Saving the lead time restricts `config.json` to SYSTEM and the local Administrators group. Each check reads the hardware adapter names from Windows.

## Logs

- `\VeeamOffline\logs\offline.log` records each check, the next run, and whether the adapters were disabled.
- `\VeeamOffline\logs\launcher.log` records starts of the scheduled task.

A dry run writes to the log without sending email or changing adapter state. For Veeam 13, run the following command from `\VeeamOffline`.

```cmd
PowerShell\pwsh.exe -NoProfile -ExecutionPolicy Bypass -File Invoke-AfterBackupOffline.ps1 -DryRun
```

## Uninstall

1. If the adapters are offline, run `\VeeamOffline\Enable-BackupNetwork.cmd` on the server itself.
2. Run `\VeeamOffline\Uninstall-VeeamOfflineHook.ps1` as administrator. It removes `VeeamOfflineAfterBackup` and `VeeamOfflineWake`, and removes the post command this tool wrote. The script preserves the current adapter state and existing Veeam backups.
3. The script leaves `\VeeamOffline` in place. Copy `config.json` and the logs if you need them, then delete that directory.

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
