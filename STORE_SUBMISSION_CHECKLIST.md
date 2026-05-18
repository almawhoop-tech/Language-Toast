# Microsoft Store Submission Checklist

## 1. Partner Center

- Create or sign in to a Microsoft Partner Center developer account.
- Reserve the app name `Language Toast`.
- Copy the Store package identity and publisher values into `packaging/msix/AppxManifest.xml`.
- Keep the fourth package version number as `0` before Store upload, for example `1.1.0.0`.

## 2. App Assets

The provided icon has been copied into `assets/`, and Store-sized assets are generated from it:

- `app_icon.ico`
- `app_icon.png`
- `Square44x44Logo.png`
- `Square71x71Logo.png`
- `Square150x150Logo.png`
- `Square310x310Logo.png`
- `Wide310x150Logo.png`
- `StoreLogo.png`

Partner Center will also require screenshots. Recommended screenshots:

- Main Status tab in English
- Tooltip settings tab
- Colors settings tab
- Arabic UI tab
- Toast visible near a text field

## 3. Privacy And Policy

This app watches mouse clicks globally and checks whether the focused UI element is editable. It does not need to transmit that information.

Use the completed policy in `PRIVACY_POLICY.md`, or publish `PRIVACY_POLICY.html` directly as a public web page. Recommended short privacy statement:

> Language Toast runs locally on your Windows device. It detects clicks and focused text fields only to show the current Windows writing language. It stores settings locally on your device and does not collect, sell, or transmit personal data.

Host the privacy policy on a public URL before Store submission if Partner Center requires one or if you choose to provide one proactively. Partner Center may also allow you to paste the privacy policy text directly. Microsoft notes that for MSIX submissions a privacy policy is required when the app accesses, collects, or transmits personal information; otherwise it may be optional, but Microsoft can still require it during certification.

## 4. Build

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_release.ps1 -UseLockedDependencies
```

For Store submission, upload `build\LanguageToast_1.1.0.0_x64.msixupload` after the Partner Center identity has been copied into `packaging\msix\AppxManifest.xml`.

Current package target:

- Windows Desktop, Windows 10 version 1809 or newer
- x64

ARM64 is not included yet. To support native ARM64, build a separate ARM64 package on a Windows ARM64 Python/toolchain and submit both packages.

## 5. Certification Testing

- Test on Windows 10 and Windows 11.
- Test install, update, and uninstall from MSIX.
- Test Notepad, Word, browser fields, Windows Search, and Windows Terminal.
- Test English and Arabic UI.
- Test pause/resume, tray restore, startup setting, and app exit.
- Test with high-DPI scaling such as 125%, 150%, and multiple monitors.
- Test standard non-admin user accounts.
- Test after sleep/resume and after Windows language changes.
- Scan the release ZIP/MSIX with Microsoft Defender.
- Run optional local Windows App Certification Kit checks if available.

## 6. Store Listing Draft

Short description:

```text
Show your current Windows writing language near the cursor when typing in supported text fields.
```

Long description:

```text
Language Toast is a lightweight Windows utility that displays the current keyboard input language near your cursor when you click inside supported text fields. It is useful for bilingual and multilingual typing workflows where you want a quick visual confirmation before typing.

Customize the toast position, font size, duration, transparency, text color, and background color. The app supports English and Arabic interface text, pause/resume, tray minimization, and startup behavior.

Language Toast runs locally on your device and stores settings locally.
```

Keywords:

```text
keyboard language, input language, typing, Arabic, English, language indicator, productivity, Windows
```
