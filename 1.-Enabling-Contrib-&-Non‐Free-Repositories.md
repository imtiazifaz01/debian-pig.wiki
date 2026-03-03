While Debian 13 enables `non-free-firmware` by default for hardware support, you still need to manually add the `contrib` and `non-free` repositories to access certain proprietary software and drivers (like `intel-media-va-driver-non-free` or `ttf-mscorefonts-installer`).

### File Information
* **File Path:** `/etc/apt/sources.list`
* **Preferred Editor:** Kate (KDE Advanced Text Editor)

### Step-by-Step Instructions
1. **Open the Folder:** Open **Dolphin** (File Manager).
2. **Navigate to Path:** Click on the address bar at the top (or press **Ctrl + L**) and type: `/etc/apt/`
3. **Open with Kate:** Right-click the file named `sources.list` and select **Open with Kate**.
4. **Edit the Lines:** Locate the lines containing `main` and `non-free-firmware`. To ensure all software components are active, append `contrib` and `non-free` to those lines.
5. **Save & Authenticate:** Press Ctrl + S. Kate will automatically prompt you for your Sudo Password to save changes to this system file.
6. **Update System:** Open a terminal and run the following command to refresh your repositories: `sudo apt update`

#### The Final Look
Your `sources.list` should look similar to this:
```text
deb [http://deb.debian.org/debian/](http://deb.debian.org/debian/) trixie main contrib non-free non-free-firmware
deb-src [http://deb.debian.org/debian/](http://deb.debian.org/debian/) trixie main contrib non-free non-free-firmware

deb [http://security.debian.org/debian-security](http://security.debian.org/debian-security) trixie-security main contrib non-free non-free-firmware
deb-src [http://security.debian.org/debian-security](http://security.debian.org/debian-security) trixie-security main contrib non-free non-free-firmware

deb [http://deb.debian.org/debian/](http://deb.debian.org/debian/) trixie-updates main contrib non-free non-free-firmware
deb-src [http://deb.debian.org/debian/](http://deb.debian.org/debian/) trixie-updates main contrib non-free non-free-firmware
```