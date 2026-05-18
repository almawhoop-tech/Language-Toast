# Language Toast

Language Toast is a lightweight Windows utility that shows the current Windows writing language near the cursor when the user clicks inside a real editable text field.

It supports English and Arabic UI text, custom toast position, font size, duration, transparency, text color, background color, tray minimization, and Windows startup behavior for unpackaged builds.

## What Was Improved

- Converted the pasted script into a small Python project under `src/language_toast`.
- Replaced the generated placeholder icon with the provided Language Toast icon assets.
- Added validated settings so corrupt or out-of-range values are repaired safely.
- Added atomic settings saves to avoid partially written JSON files.
- Added a log file at `%LOCALAPPDATA%\LanguageToast\language_toast.log`.
- Moved global mouse click handling through a main-thread queue for safer Tkinter behavior.
- Prevented duplicate toast flashes from the same click.
- Clamped the toast to the visible virtual desktop so it does not appear off-screen.
- Improved DPI handling, shutdown cleanup, tray failure handling, and Store-package startup messaging.
- Added generated app icons, a PyInstaller spec, and MSIX packaging files.

## Requirements

- Windows 10 or Windows 11
- Python 3.10+
- Windows SDK if you want to create a local `.msix`
- Microsoft Partner Center developer account for Microsoft Store publication

## Simple Release Build

Open PowerShell in this folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_release.ps1 -UseLockedDependencies
```

This creates:

```text
dist\LanguageToast\LanguageToast.exe
build\LanguageToast-portable.zip
RUN_LANGUAGE_TOAST.cmd
```

To test the app on this computer, double-click `RUN_LANGUAGE_TOAST.cmd` or run `dist\LanguageToast\LanguageToast.exe`.

Do not run files from `build\language_toast\`. That folder is PyInstaller's temporary working folder, and its executable is not the release app.

If the Windows SDK is installed, it also creates:

```text
build\LanguageToast.msix
build\LanguageToast_1.1.0.0_x64.msixupload
```

## Development

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe scripts\make_icons.py
.\.venv\Scripts\python.exe -m language_toast
```

If the package is not installed editable, run with `PYTHONPATH`:

```powershell
$env:PYTHONPATH = "$PWD\src"
.\.venv\Scripts\python.exe -m language_toast
```

## Build A Windows App

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1 -UseLockedDependencies
```

The executable will be created at:

```text
dist\LanguageToast\LanguageToast.exe
```

## Create A Local MSIX

After building the executable and installing the Windows SDK:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\package_msix.ps1
```

The local package and Store upload archive will be created at:

```text
build\LanguageToast.msix
build\LanguageToast_1.1.0.0_x64.msixupload
```

For local installation, the MSIX must be signed with a trusted certificate. Microsoft Store packages are signed by Microsoft after certification.

## Microsoft Store Notes

Before final submission, update `packaging/msix/AppxManifest.xml` with the exact package identity and publisher information from Partner Center. For Store submission, upload the package through Partner Center or use the Microsoft Store Developer CLI.

Useful docs:

- https://learn.microsoft.com/windows/apps/publish/
- https://learn.microsoft.com/windows/apps/publish/publish-your-app/msix/app-certification-process/
- https://learn.microsoft.com/windows/apps/publish/msstore-dev-cli/overview
