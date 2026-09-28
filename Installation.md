# Stache Caddie Installation Guide

Welcome to the Stache Caddie ecosystem! Running Stache Caddie requires two parts: the **Windows Host Application** (which runs on your GSPro PC) and the **Mobile Client** (which acts as your remote).

---

## 1. Installing the Windows Host

1. Navigate to our [Latest Releases](https://github.com/btardell/stachecaddie-support/releases/latest) page.
2. Download the `StacheCaddie_Installer_vX.X.X.zip` file.
3. Extract the `.zip` file on your Windows desktop.
4. Run the extracted `StacheCaddie_Installer.exe` and follow the setup wizard.
5. Once installed, locate the **Stache Caddie** shortcut on your Desktop.
6. Launch the application. It will automatically place a small icon in your Windows Taskbar tray (bottom right).

> [!CAUTION]
> In the case Windows blocks Stache Caddie from injecting keystrokes or trackpad signals into GSPro, try running the Windows connector as Administrator.

Right-click the shortcut -> **Properties** -> **Compatibility** tab -> Check **Run this program as an administrator** -> Click OK.

> [!NOTE]
> By default, Stache Caddie runs in **Zero-Config Mode**. Any device on your local Wi-Fi network running the mobile app can connect instantly without passwords.

---

## 2. Optional Advanced Security: Required PIN Mode

If you are running a commercial venue or playing on a shared public network (like a campus or apartment network), you should enforce strict pairing using `--require-pin`. This prevents unauthorized phones from hijacking your GSPro cursor.

### Enabling Required PIN Mode:
You can boot the application with physical security locks natively by modifying your Windows shortcut.

1. Locate your Stache Caddie shortcut on your Desktop (or in the Start Menu).
2. Right-click the shortcut and select **Properties**.
3. In the **Target** field, add a space and then type `--require-pin` at the very end of the line.
   *Example:* `"C:\Program Files\StacheCaddie\StacheCaddieHost.exe" --require-pin`
4. Click **Apply** and then **OK**.
5. Close any running instance of Stache Caddie from the taskbar, then launch it using your modified shortcut.

### How PIN Pairing Works:
When `--require-pin` is active, the system acts like a Smart TV:
1. When you launch the Stache Caddie Mobile App and connect to your PC, the app will freeze and prompt you for a 4-Digit Security PIN.
2. A Windows Notification will immediately pop up on your GSPro computer screen displaying the temporary PIN.
3. Type that PIN into your phone. 
4. The PC permanently remembers your phone's unique device signature. You will never be asked for a PIN on that phone again unless you uninstall the app.

---

## 3. Getting the Mobile Client
The Stache Caddie mobile app is officially available on both iOS and Android. Download it directly from your device's app store:
* **iOS & iPadOS:** Download on the [Apple App Store](https://apps.apple.com) *(Search for **"Stache Caddie"**)*
* **Android:** Get it on [Google Play](https://play.google.com) *(Search for **"Stache Caddie"**)*
> **Note:** Once installed, ensure your mobile device is connected to the same Wi-Fi network as your Windows GSPro simulation PC. The app will automatically discover and link with your running Stache Caddie Connector.
