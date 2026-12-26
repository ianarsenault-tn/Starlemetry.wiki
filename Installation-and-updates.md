## Download Starlemetry 0.13.1 for Windows

**[Download Starlemetry-Windows-x64.zip](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.13.1/Starlemetry-Windows-x64.zip)** · [SHA-256 checksum](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.13.1/Starlemetry-Windows-x64.zip.sha256) · [Release notes](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.13.1) · [All releases](https://github.com/ianarsenault-tn/Starlemetry/releases)

Starlemetry is a portable Windows application. The ZIP contains the launcher, runtime, model library and offline guide. The source archives on GitHub omit the application binaries and models.

| Requirement | What to use |
| --- | --- |
| Computer | The same Windows x64 PC running Star Citizen |
| Browser | A current version of Edge or Chrome with WebGL 2 |
| Storage | Allow about 2 GB for the ZIP and extracted files. |
| Display | One monitor works. A second monitor keeps instruments visible while you play. |
| Game | Star Citizen Alpha 5.0.0 for live data. The atlas, Fleet and saved replays work offline. |

### Extract and launch

1. Open **Downloads** in File Explorer, right-click the ZIP and choose **Extract All**. Pick a writable location such as Documents.
2. Open the extracted **Starlemetry** directory. Keep **Starlemetry.exe**, **START HERE.html**, **Resources** and **Notices** together. Windows may show the launcher as **Starlemetry** with type **Application**.
3. Double-click **Starlemetry.exe**. Minimize the launcher window and leave it running. If a tab does not open, paste the complete address from the window into your browser. The port changes on launch.
4. Move the dashboard to your chosen screen and press **F** for full screen. Select **Fleet** to browse ships and vehicles. Choose **Edit layout** to pin readings for the selected model, or go straight to **Connect**.
5. Follow [[Connecting to Star Citizen]] for live data. **Flight settings → Open the user guide** works offline too.

![The atlas at first launch](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/first-launch.jpg)

**Pair an iPhone or tablet without installing a certificate.** In **Flight settings → Pair device**, choose **Starlemetry.com**, then select the Ethernet or Wi-Fi adapter connected to your home router. Choose **Start pairing** and scan the private QR code. Open [mfd.starlemetry.com](https://mfd.starlemetry.com/) in your regular browser, allow local network access if prompted and enter the eight digits from your PC.

Leave the PC dashboard tab open. Internet access is needed to load the display and introduce the browsers. Once connected, vehicle readings and commands travel directly over your home network. Game controls are optional and start locked.

**Switching from 0.11 or earlier?** Your existing IP-address bookmark still uses the offline method. To switch, choose **Unpair** on the PC and scan the new invitation once. Leave **Remember this device** selected and bookmark the new MFD address in the same browser. Your button layouts stay saved.

See [[Vehicle MFD and device pairing]] for the offline method and troubleshooting.

### Verify your download

The Windows launcher is unsigned. Follow your Windows security policy. To check the download, open PowerShell in the download folder and run

```powershell
(Get-FileHash .\Starlemetry-Windows-x64.zip -Algorithm SHA256).Hash
```

Compare all 64 characters with the checksum on the same release. If they differ, discard the ZIP and download a fresh copy. For **Starlemetry 0.13.1 only**, the SHA-256 is `7a19283a117fe92af14fc273ccdb14a68805c96a8035d4534d67baef0ad35f15`.

### Update or uninstall

Stop any recording and exit the old launcher. If an earlier build has no Exit button, use **Ctrl+C** in its window after saving. Extract the new ZIP into a **fresh folder**. Launch it and check the number at the top of **Flight settings**. Confirm that your layouts load before retiring the old copy. Mixing Resources from different releases can break models.

If you already paired through Starlemetry.com, keep the PC dashboard open and reload [mfd.starlemetry.com](https://mfd.starlemetry.com/) in your paired browser. Keep website data so your device remembers the connection. See [[Vehicle MFD and device pairing]].

To uninstall, exit the launcher and remove the application directory. Layouts and recordings remain in the separate [local data folder](https://github.com/ianarsenault-tn/Starlemetry/wiki/Privacy-and-storage).
