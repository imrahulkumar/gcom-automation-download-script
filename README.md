# CP PLUS DVR recording export automation

This script signs in to the CP PLUS DVR web view, opens recorded video search, selects a date and camera, and submits an MP4 clip export.

For each date, the script opens a separate browser window for CAM5 and another for CAM6. Each export uses this folder:

```text
C:\Users\NSUT-WC\Documents\gcom-record\automation
```

## Requirements

- Windows
- Python 3.10 or newer
- Access to the DVR at `https://192.168.29.142/`

## First-time setup

Open PowerShell in this project folder and run:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m playwright install chromium
```

The launcher uses `.venv` automatically. You do not need to activate it.

## Run an export

Export CAM5 and CAM6 for one date:

```powershell
.\run_cpplus.ps1 --date 2026-12-28
```

Enter the date as `YYYY-MM-DD`. If you omit `--date`, the script asks for it when it starts.

Export both cameras for multiple dates:

```powershell
.\run_cpplus.ps1 --date 2026-12-26 --date 2026-12-27
```

That opens four browser windows: CAM5 and CAM6 for each date.

If you do not pass a `--camera` flag, the script runs both CAM5 and CAM6 for every date. To run only one camera, use `--camera 5` or `--camera 6`:

```powershell
.\run_cpplus.ps1 --date 2026-12-27 --camera 5
```

You can repeat `--camera` to choose both explicitly:

```powershell
.\run_cpplus.ps1 --date 2026-12-27 --camera 5 --camera 6
```

## Password handling

If no password is stored, the script prompts for it without displaying the characters.

To save or update the password in Windows Credential Manager:

```powershell
.\run_cpplus.ps1 --date 2026-12-28 --save-password
```

Enter the password twice. Later runs reuse the saved credential for the configured DVR address. The username defaults to `admin`.

Remove the saved password with:

```powershell
.\run_cpplus.ps1 --forget-password
```

## What the automation does

For each date and selected camera, it:

1. Opens a browser window and signs in.
2. Opens **Video** and selects the requested date.
3. Clears the camera checkboxes and selects CAM5 or CAM6.
4. Clicks the video trim control, then the save control.
5. Sets the export folder and MP4 format, then clicks **OK**.

If an export fails, the script prints the error, closes that export's window, and retries it once in a new window. Successful windows remain open for inspection. Close the browser windows when finished.

## Configuration

Optional environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `CPPLUS_URL` | `https://192.168.29.142/#/` | DVR web address |
| `CPPLUS_USERNAME` | `admin` | Login username |
| `CPPLUS_PASSWORD` | Saved credential or hidden prompt | Login password |
| `CPPLUS_PROTOCOL` | `TCP` | Login protocol |

The script accepts the DVR's HTTPS certificate because the local web interface uses a certificate the browser does not trust by default.
