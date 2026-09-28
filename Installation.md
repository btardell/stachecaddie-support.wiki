# Stache Caddie Installation Guide

Welcome to the Stache Caddie ecosystem! Running Stache Caddie requires two parts: the **Windows Host Application** (which runs on your GSPro PC) and the **Mobile Client** (which acts as your remote).

---

## 1. Installing the Windows Host

1. Navigate to our [Latest Releases](https://github.com/btardell/stachecaddie-support/releases/latest) page.
2. Download the `StacheCaddie_Installer_vX.X.X.zip` file.
3. Extract the `.zip` file on your Windows desktop.
4. Run the extracted `StacheCaddie_Installer.exe` and follow the setup wizard.
5. Once installed, launch **Stache Caddie** from your Desktop shortcut or Start Menu.
6. The application will place a small green mustache icon in your Windows Taskbar system tray (bottom-right corner near the clock).

> [!CAUTION]
> If Windows or your antivirus blocks Stache Caddie from injecting keystrokes or trackpad signals into GSPro, run the Windows connector as Administrator:
> Right-click the shortcut -> **Properties** -> **Compatibility** tab -> Check **Run this program as an administrator** -> Click **OK**.

> [!NOTE]
> By default, Stache Caddie runs in **Zero-Config Mode**. Any device on your local Wi-Fi network running the mobile app can connect instantly without passwords.

---

## 2. Optional Advanced Security: Required PIN Mode

If you run a commercial venue or play on a shared public network (such as an apartment complex, campus, or club network), you can enforce strict pairing using `--require-pin`. This prevents unauthorized devices from controlling your GSPro cursor.

### Enabling Required PIN Mode
1. Locate your Stache Caddie shortcut on your Desktop (or in the Start Menu).
2. Right-click the shortcut and select **Properties**.
3. In the **Target** field, add a space and `--require-pin` at the very end of the line:
   ```text
   "C:\Program Files\StacheCaddie\StacheCaddieHost.exe" --require-pin
   ```
4. Click **Apply** and then **OK**.
5. Close any running instance of Stache Caddie from the taskbar, then launch it using your modified shortcut.

### How PIN Pairing Works
When `--require-pin` is active:
* When an unrecognized mobile device connects, the mobile app displays a 4-Digit PIN entry screen.
* A Windows notification balloon and screen banner will pop up on your GSPro PC displaying a temporary 4-digit PIN.
* Type that PIN into your phone to authenticate.
* The PC permanently remembers your phone's unique device signature—you will not need to pair again on that device.

---

## 3. Getting the Mobile Client

The Stache Caddie mobile app is officially available on iOS and Android:

* **iOS & iPadOS**: Download on the **[Apple App Store](https://apps.apple.com/)** (Search for *"Stache Caddie"*)
* **Android**: Get it on **[Google Play](https://play.google.com/store)** (Search for *"Stache Caddie"*)

> [!TIP]
> Downloaded the mobile app first? Open the app and tap **Copy PC Download Link** on the connection screen to quickly email or message the Windows installer link to your GSPro PC!

*Once installed, ensure your mobile device is connected to the same Wi-Fi network as your Windows PC. The app will automatically discover and link with your running Stache Caddie Connector.*

---

## 4. Troubleshooting & Connection Guide

Stache Caddie uses automatic UDP discovery to connect your mobile device to your PC instantly. If the app cannot find your PC automatically (common on mesh Wi-Fi, dual-band 2.4/5GHz routers, or strict firewall networks), follow these troubleshooting steps:

### 1. Find Your Host PC IP Address
The Stache Caddie Windows Connector displays your PC's local IP address directly in the system tray:
1. Look at your Windows Taskbar in the bottom-right corner (next to the clock).
2. Click the small **`^`** (*Show hidden icons*) arrow if the icon is hidden.
3. Locate the **Stache Caddie** icon (green mustache).
4. Right-click the icon to open the context menu:
   * The top line displays: **`Host IP: 192.168.x.x`**
   * *(It also displays your running App Version and a link to View Debug Logs).*

### 2. Connect Manually from the Mobile App
1. On your phone or tablet, open Stache Caddie.
2. If automatic discovery times out, the app will automatically open the **"Let's Connect Manually!"** screen.
   *(You can also navigate to the **Admin** tab → scroll to **Connection Details** → tap **Reconnect**).*
3. Type the **Host IP** found in Step 1 into the input field (e.g., `192.168.1.75`).
4. Tap **Connect**.
5. Once connected, the app remembers your IP address for future launches!

### 3. In-App Network Diagnostics (Admin Tab)
If you are unsure whether your phone and PC are on the same subnet (e.g., separate 2.4GHz vs 5GHz bands or a guest network):
1. On your mobile device, open Stache Caddie → tap the **Admin** tab.
2. Scroll down to **Connection Details** → **Network Details**.
3. Tap **Scan Local Subnet Protocol** *(approve the OS local network/location prompt if requested)*.
4. The app inspects your active Wi-Fi connection and outputs:
   * **`DEVICE IP`**: Your phone/tablet's local IP address.
   * **`SUBNET MASK`**: Your subnet mask (typically `255.255.255.0`).
   * **`GATEWAY IP`**: Your router's base IP address.

> [!TIP]
> **Subnet Check**: Compare your mobile **`DEVICE IP`** with your PC's **`Host IP`** (from the Windows tray). The first three sets of numbers should match (e.g., both start with `192.168.1.xxx`). If the gateway or IP prefix differs, your phone and PC are on separate networks or guest Wi-Fi.

### 4. PIN Pairing (Only if `--require-pin` is Enabled)
* If you enabled `--require-pin` (Section 2), the first time a device connects, a Windows notification balloon appears:
  ```text
  Stache Caddie Pairing: Type PIN 'XXXX' into your Stache Caddie mobile app to verify this device locally.
  ```
* Enter the 4-digit PIN into your mobile app.
* *(Note: In default Zero-Config Mode, this step is skipped entirely and connection is immediate).*

### 5. Quick Pre-Flight Checklist
* **Same Wi-Fi Network**: Ensure your phone is connected to your primary home/simulator Wi-Fi, not a guest network (guest networks isolate devices from communicating with each other).
* **Windows Firewall**: If Windows Firewall prompted you on first launch, ensure **Private networks** access was allowed.
* **Connector Running**: Ensure the green mustache icon is present in the Windows taskbar tray before opening the mobile app.