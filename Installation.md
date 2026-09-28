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
* **iOS & iPad:** Download on the [Apple App Store](https://apps.apple.com) *(Search for **"Stache Caddie"**)*
* **Android:** Get it on [Google Play](https://play.google.com) *(Search for **"Stache Caddie"**)*
> **Note:** Once installed, ensure your mobile device is connected to the same Wi-Fi network as your Windows GSPro simulation PC. The app will automatically discover and link with your running Stache Caddie Connector.

---

## 4. Troubleshooting & Connection Guide

Stache Caddie uses automatic UDP discovery to connect your mobile device to your PC instantly. If the app cannot find your PC automatically (common on mesh Wi-Fi, dual-band routers, or strict firewall networks), follow these quick steps:

#### 1. Find Your Host PC IP Address

The Stache Caddie Windows Connector displays your PC's local IP address directly in the Windows system tray:

1. Look at your **Windows Taskbar** in the bottom-right corner (next to the clock).
2. Click the small **`^` (Show hidden icons)** arrow if the icon is tucked away.
3. Locate the **Stache Caddie icon** (green mustache icon).
4. **Right-click the icon** to open the context menu:
   * The top line will display: **`Host IP: 192.168.x.x`**
   * (It also displays your running **`App Version`** and a link to **`View Debug Logs`**).

---

#### 2. Connect Manually from the Mobile App

1. On your phone or tablet, open **Stache Caddie**.
2. If automatic discovery times out, the app will automatically open the **"Let's Connect Manually!"** screen.
   *(You can also navigate to the **Admin** tab &rarr; scroll to **Connection Details** &rarr; tap **Reconnect**).*
3. Type the **Host IP** numbers found in Step 1 into the input field (e.g., `192.168.1.75`).
4. Tap **Connect**.
5. Once connected successfully, the app will remember your IP for future launches!

---

#### 3. In-App Network Diagnostics (Admin Tab)

If you're unsure whether your phone and PC are even on the same subnet (e.g., dual-band 2.4GHz vs. 5GHz routers, mesh nodes, or guest networks):

1. On your mobile device, open **Stache Caddie** &rarr; tap the **Admin** tab.
2. Scroll down to **Connection Details &rarr; Network Details**.
3. Tap **"Scan Local Subnet Protocol"**:
   *(iOS/Android will prompt for local network/location permission required to read Wi-Fi routing tables).*
4. The app will inspect your active Wi-Fi connection and output:
   * **`DEVICE IP`**: Your mobile device's local network IP.
   * **`SUBNET MASK`**: Your subnet (typically `255.255.255.0`).
   * **`GATEWAY IP`**: Your router's base address.

> 💡 **Troubleshooting Tip:** Compare your mobile `DEVICE IP` with your PC's `Host IP` (from the Windows system tray). The first three sets of numbers should match (e.g., both should be `192.168.1.xxx`). If your Gateway or IP ranges don't match, your phone and PC are on separate networks or a guest Wi-Fi.

---

#### 4. Pairing Security PIN (First-Time Connection)

To prevent unauthorized devices on your network from controlling your simulator:
* When a new mobile device connects for the very first time, a Windows desktop notification balloon will appear in the bottom-right corner:
  > **Stache Caddie Pairing**  
  > *"Type PIN 'XXXX' into your Stache Caddie mobile app to verify this device locally."*
* Enter the 4-digit PIN displayed on your PC screen into your mobile app to authenticate. This only needs to be completed once per device.

---

#### 5. Common Checklist
* **Same Wi-Fi Network:** Ensure your phone/tablet is connected to the same home Wi-Fi network as your PC (not a separate "Guest" network, which isolates devices from talking to each other).
* **Windows Firewall:** When you first launched the Stache Caddie Connector, Windows Firewall may have prompted you to allow network access. Ensure **Private networks** is checked.
* **Connector Running:** Make sure the Stache Caddie Connector icon is visible in your Windows system tray.
