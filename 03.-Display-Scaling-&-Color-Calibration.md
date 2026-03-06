The Lenovo IdeaPad Slim 3 features a 1200p display that often looks too small at 100% scaling. Additionally, the 45% NTSC panel requires specific color tuning to avoid washed-out or clipped colors.

### A. Environment Scaling Policy
To prevent blurry icons in various menus when using fractional scaling, we need to set a specific rounding policy in the system environment.

1. **Open File:** Open `/etc/environment` in **Kate**.
2. **Add Policy:** Add the following line to the end of the file:

   ```text
   QT_SCALE_FACTOR_ROUNDING_POLICY=Round
3. **Save & Authenticate:** Press Ctrl + S and enter your password when prompted by Kate.

<br>

### B. Fixing SDDM Scaling (Login Screen)
By default, the SDDM login screen ignores your 125% scaling and renders at 100%, making everything look tiny. Since the configuration files are in system directories, we will use `kio-admin` to manage them easily.

#### 1. Gaining Admin Access
If you haven't already, ensure **kio-admin** is installed to edit system files directly in Dolphin:
```bash
sudo apt install kio-admin
```

* **Open Dolphin:** Navigate to the root folder (/).

* **Elevate Privileges:** Right-click and select "Open as Administrator". Input your password when prompted.

#### 2. Creating the Configuration File
We need to force the Qt environment to scale the greeter.
* Navigate to /etc/sddm.conf.d/. (If the folder sddm.conf.d doesn't exist, create it).
* Create a new text file named hidpi.conf.
* Paste the following configuration inside:

   ```text
   [General]
   GreeterEnvironment=QT_SCREEN_SCALE_FACTORS=1.25,QT_FONT_DPI=120

   [Wayland]
   EnableHiDPI=true
   ```
* **Save the file.** Your login screen will now match your 125% desktop scaling.

<br>

### C. KDE Plasma Display Settings
For the best balance of workspace and readability on this 14-inch screen, use the following settings in **System Settings** > **Display & Monitor**:

1. **Resolution Scaling:** Set to 125%.

2. **ICC Profile:** Select the Built-in ICC Profile provided by the manufacturer.

3. **Color Intensity:** Set sRGB Color Intensity to 50%.

> **Note:** On this 45% NTSC panel, 50% intensity provides the best balance between vibrant colors and maintaining detail (preventing clipping).

---

<br>

# 🔄 REBOOT REQUIRED
> **Note:** For the changes in the previous sections—specifically the **GRUB timeout**, **Fastboot**, and **UI Scaling**—to take effect, a system restart is necessary. 

### How to Reboot:
* **Terminal:** Type `reboot` and press Enter.
* **GUI:** Open the **Application Launcher** > **Restart**.
