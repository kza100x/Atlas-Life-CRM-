# Installing Atlas on Windows

Works on Windows 10 and 11 (64-bit).

### Why you see warnings
Microsoft charges developers for a certificate that registers their apps. Atlas doesn't have one yet, so your browser and Windows both say they **don't recognise it**. That message appears for every unregistered app. It doesn't mean anything was found. You confirm once and Windows remembers.

## 1. Download
From the **[latest release](../../releases/latest)**, download `Atlas-<version>-Windows.zip`.

Your browser may warn you that the file **"isn't commonly downloaded"**:
- **Microsoft Edge:** point at the download, click **⋯** → **Keep**. If Edge asks again, click **Show more** → **Keep anyway**.
- **Google Chrome:** click **Keep** in the downloads bubble. If it only shows *Delete*, open the downloads page (Ctrl+J) and choose **Keep** or **Download suspicious file**.

## 2. Install
1. Right-click the downloaded `.zip`, choose **Extract All**, then **Extract**. Don't run Atlas from inside the zip.
2. Move the **Atlas** folder somewhere permanent, such as a new folder called **Apps** in your user folder. Don't use `Documents\Atlas`: that's where your data is kept.
3. Open the folder and double-click **Atlas** (Atlas.exe).
4. If you see a blue screen saying **"Windows protected your PC"**, click **More info**, then **Run anyway**.
5. To find it easily, right-click **Atlas** in the taskbar while it's open and choose **Pin to taskbar**.

### If something else happens
| You see | Do this |
|---|---|
| **"Smart App Control blocked an app that may be unsafe"** (some new Windows 11 PCs) | This setting has no "run anyway" option. Your choices are: switch it off in **Windows Security → App & browser control → Smart App Control settings → Off** (you can't switch it back on without resetting Windows), or use Atlas on a different computer. |
| **The download or Atlas.exe vanished** | Your antivirus may have quarantined it. In **Windows Security → Virus & threat protection → Protection history**, select it and choose **Allow**. |
| **Windows asks whether Atlas can use your network** | Allow it on **Private networks**. This is only for the older Wi-Fi phone method. |

## Your data
- Atlas saves to `Documents\Atlas\atlas-data.json` within a second of every change, with daily backups in `Documents\Atlas\Backups`.
- **Atlas logo → Settings and data** lets you open the folder, back up, restore, or move the folder into **OneDrive** for an off-computer copy.

## Updating
In Atlas, go to **Atlas logo → Settings and data → Updates** and click **Update and restart**. If you don't see Updates, download the newer zip and replace your Atlas folder with the new one. Your data isn't affected, because it's kept in `Documents\Atlas`.

## Uninstalling
Close Atlas and delete the program folder. If you used an older installer, go to **Settings → Apps → Atlas → Uninstall**. Your data stays in `Documents\Atlas` until you delete it yourself.
