## Download Windows Beta 3 Preview 3

**[Download Starlemetry-Windows-x64.zip](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.1.0-beta.3.preview.3/Starlemetry-Windows-x64.zip)** · [SHA-256 checksum](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.1.0-beta.3.preview.3/Starlemetry-Windows-x64.zip.sha256) · [Release notes](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.1.0-beta.3.preview.3) · [All releases](https://github.com/ianarsenault-tn/Starlemetry/releases)

Starlemetry is a portable Windows application. The ZIP contains the launcher, runtime, model library and offline guide. The source archives on GitHub omit the application binaries and models.

| Requirement | What to use |
| --- | --- |
| Computer | The same Windows x64 PC running Star Citizen |
| Browser | A current version of Edge or Chrome with WebGL 2 |
| Storage | Allow at least 2.5 GB for the download and extracted files |
| Display | One monitor works. A second monitor keeps instruments visible while you play. |
| Game | Star Citizen Alpha 5.0.0 for live data. Practice mode runs without a game connection. |

### Extract and launch

1. Open **Downloads** in File Explorer, right-click the ZIP and choose **Extract All**. Pick a writable location such as Documents.
2. Open the extracted **Starlemetry** directory. Keep **Starlemetry.exe**, **START HERE.html**, **Resources** and **Notices** together. Windows may show the launcher as **Starlemetry** with type **Application**.
3. Double-click **Starlemetry.exe**. Minimize the launcher window and leave it running. If a tab does not open, paste the complete address from the window into your browser. The port changes on launch.
4. Move the dashboard to your chosen screen, press **F** for full screen and select **Test flight**. Try **Next phase**. Choose **End test** to return to the atlas.
5. Follow [[Connecting to Star Citizen]] for live data. **Flight settings → Open the user guide** works offline too.

![The atlas at first launch](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/first-launch.jpg)

### Verify your download

The beta is unsigned. Follow your Windows security policy. To check the download, open PowerShell in the download folder and run

```powershell
(Get-FileHash .\Starlemetry-Windows-x64.zip -Algorithm SHA256).Hash
```

Compare all 64 characters with the checksum on the same release. If they differ, discard the ZIP and download a fresh copy. For **Beta 3 Preview 3 only**, the SHA-256 is `14ea5dc410dd8a879b115873364ebf54f43418644f00021817219700b243f2a8`.

### Update or uninstall

Stop any recording and exit the old launcher. For Beta 1, use **Ctrl+C** in its window after saving. Extract the new ZIP into a **fresh folder**. Launch it and check that your layouts load before retiring the old copy. Mixing Resources from different releases can break models.

To uninstall, exit the launcher and remove the application directory. Layouts and recordings remain in the separate [local data folder](Privacy-and-storage).
