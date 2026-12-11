# <sub><img src="assets/app-icon.png" width="30" height="30" align="top" alt=""></sub>&nbsp;SSH Camera

Turn an Android phone into a motion-activated camera. SSH Camera sends PNG snapshots and MP4 clips to your own SSH server. By default, it encrypts snapshots, previews, and clips before upload, so the server stores them as encrypted files.

Use a second Android phone or a Windows, macOS, or Linux computer to watch live, browse recordings, and control the camera.

![SSH Camera desktop client showing a live kitchen camera and recent snapshots](assets/desktop-screenshot.png)

*Desktop client shown with a generated demo camera feed and sample recordings.*

[Download and install](#download-and-install) · [Set up the camera](#set-up-the-camera) · [Pair a client](#pair-a-client) · [Troubleshooting](#troubleshooting)

## What you need

- **Camera phone.** A phone running Android 7.0 or later with a camera, a stable network connection, and a charger for long sessions.
- **SSH server.** For uploads and client access, use an OpenSSH server that the camera and your clients can reach. A Linux machine on your local network works for use at home. To connect from elsewhere, use a server reachable from both networks or connect your devices through a VPN.
- **Viewing device.** Use a second Android phone or a desktop client. You can also [enable browser access](#optional-browser-access) for devices such as an iPhone or iPad.

## Download and install

Open **Releases** on this repository's GitHub page, select the latest release, and expand **Assets**. Download the app package for your device from the table. File names below show the version as `<version>`. GitHub's **Source code** archives are snapshots of the repository.

| Device | Release asset | Requirements |
| --- | --- | --- |
| Android phone | `SshCamera-<version>-release.apk` | Android 7.0 or later |
| Windows PC (x64) | `SshCamera-<version>-windows-x64.zip` | Java is bundled |
| Mac with Apple silicon | `SshCamera-<version>-macos-arm64.jar` | ARM64 Java 17 or later |
| Intel Mac | `SshCamera-<version>-macos-x64.jar` | x64 Java 17 or later |
| Linux PC (Intel or AMD 64-bit) | `SshCamera-<version>-linux-x64.jar` | x64 Java 17 or later and a graphical desktop |
| Linux PC (ARM64) | `SshCamera-<version>-linux-arm64.jar` | ARM64 Java 17 or later and a graphical desktop |

### Android

1. Download the APK on your phone and open it from your browser's downloads or the **Files** app. Some older releases use the `-debug.apk` suffix.
2. If Android prompts you, tap **Settings** and enable **Allow from this source** for the app that opened the APK. Return to the installer and tap **Install**. You can turn off the permission afterwards. [Android installation help](https://support.google.com/pixelphone/answer/7391672?hl=en)
3. Open **SSH Camera**. Choose **Camera** on the phone that will record or **Client** on the phone you will use to watch. You can change this later under **Settings → App mode**.
4. Grant camera access when prompted for monitoring or QR scanning. Allow notifications for monitoring status and client alerts. Grant microphone access if you enable **Record sound**.

Reuse the same APK on both phones. For an update, open the newer APK over the existing installation and choose **Update** when offered.

| Android Camera mode | Android Client mode |
| --- | --- |
| <img src="assets/android-camera-dark.png" width="300" alt="SSH Camera in dark mode detecting motion and showing recent recordings"> | <img src="assets/android-client-dark.png" width="300" alt="SSH Camera client in dark mode showing the live feed and recent snapshots"> |

Both screens show the same demo camera in Android Emulator.

### Windows

1. Right-click the ZIP and choose **Extract All**.
2. Open the extracted `SshCamera-<version>-windows` folder and double-click **SSH Camera.exe**.
3. Keep the `app` and `runtime` folders beside the executable. To move the program, move the whole extracted folder. You can create a shortcut to the executable for future launches.

### macOS

1. Open **Apple menu → About This Mac**. Choose the `macos-arm64` JAR if it lists an Apple chip or `macos-x64` if it lists an Intel processor.
2. Download the macOS `.pkg` installer for a matching build of Java 17 or later. Open it and follow the installer, then run `java -version` in **Terminal** to check the active version. [Temurin downloads](https://adoptium.net/temurin/releases/?version=17)
3. In Terminal, go to the download folder and launch the JAR. The examples below use version `1.0.42`. Replace it with the version you downloaded.

   ```bash
   cd ~/Downloads
   java -jar SshCamera-1.0.42-macos-arm64.jar
   ```

   On an Intel Mac, use `java -jar SshCamera-1.0.42-macos-x64.jar`.

### Linux

1. Run `uname -m` in a terminal. Choose the `linux-x64` JAR for `x86_64` or `linux-arm64` for `aarch64`.
2. Install Java 17 or later with your distribution's package manager or download a matching Temurin build. Run `java -version` to check the active version. [Temurin installation guide](https://adoptium.net/installation)
3. From a terminal inside your graphical desktop session, launch the JAR. Adjust the folder and file name to match your download.

   ```bash
   cd ~/Downloads
   java -jar SshCamera-1.0.42-linux-x64.jar
   ```

   On ARM64, use `java -jar SshCamera-1.0.42-linux-arm64.jar`.

On macOS and Linux, keep the terminal open while the app is running. If closing the window leaves SSH Camera in the system tray, choose **Exit** from the tray icon to quit.

## Set up the camera

### 1. Prepare the SSH server

The example uses Ubuntu or Debian, a dedicated account named `camera`, SSH port `22`, and an upload folder named `sshcamera`. Run the server commands as a user with `sudo` access. [Ubuntu OpenSSH guide](https://ubuntu.com/server/docs/how-to/security/openssh-server/)

Check whether the OpenSSH server package is already installed.

```bash
dpkg-query -W -f='${db:Status-Status}\n' openssh-server
```

If the command prints `installed`, skip the installation block. If the package is missing or the command prints `config-files`, install it.

```bash
sudo apt update
sudo apt install openssh-server
```

Check whether the SSH service or its systemd socket is active. Run `sudo systemctl enable --now ssh` if neither is active.

```bash
systemctl is-active ssh.service ssh.socket
```

Create the dedicated account and the upload folder.

```bash
sudo adduser --disabled-password --gecos "" camera
sudo install -d -o camera -g camera -m 700 /home/camera/.ssh /home/camera/sshcamera
sudo -u camera touch /home/camera/.ssh/authorized_keys
sudo chmod 600 /home/camera/.ssh/authorized_keys
```

Use the server address the phone can reach, such as the server's LAN address on your home Wi-Fi. The SSH port should be reachable from the camera and the clients.

#### Optional SSH key import by QR code

If you already have a dedicated Ed25519 key for SSH Camera, you can show it as a QR code in a terminal on the computer that holds the key. The example uses Ubuntu or Debian. Substitute the path to your private key in the second command. [qrencode manual](https://manpages.debian.org/trixie/qrencode/qrencode.1.en.html)

```bash
sudo apt install qrencode
qrencode -t ansiutf8 < "$HOME/.ssh/sshcamera_ed25519"
```

On the camera phone, open **Settings → Upload via SSH (SFTP) → Import → Scan QR code**. Scan the code and enter the key passphrase if prompted. If monitoring is running, stop it before scanning. The QR code contains the private key. Keep it off shared screens and close the terminal after importing. Use only the matching public key in the server's `authorized_keys`.

### 2. Set up uploads and authorize the camera

On the camera phone, open **Settings → Upload via SSH (SFTP)** and turn on **Upload snapshots and videos**.

| Setting | What to enter |
| --- | --- |
| **Server (host or IP)** | Your SSH server address, for example `192.168.1.50` |
| **Port** | `22` or the SSH port configured on your server |
| **User** | `camera` |
| **Folder on the server** | `sshcamera`, relative to the camera account's home directory |

1. Tap **Create Ed25519 key** or [import a dedicated key by QR code](#optional-ssh-key-import-by-qr-code). Copy the public key shown by the app. It is a single line starting with `ssh-ed25519`.
2. For live view and remote controls, open **Settings → Remote control**, turn on **Accept commands via SSH**, and leave **Port on the server** at `8822` for the first camera. Tap **Copy instructions**. In that text, find the single line starting with `restrict,port-forwarding` that ends with your public key. Paste that whole line into the account's `authorized_keys` file.

   ```bash
   sudoedit /home/camera/.ssh/authorized_keys
   ```

   For uploads and playback only, leave **Remote control** off. Paste your public key into `authorized_keys` with `restrict,command="internal-sftp"` followed by a space before `ssh-ed25519`. Use one entry per key. [OpenSSH key options](https://man.openbsd.org/sshd.8#AUTHORIZED_KEYS_FILE_FORMAT)
3. On the server, display its host key fingerprint. Then tap **Test connection** on the phone. Check that writing is allowed and compare the fingerprint shown by the app with the server's output. If the app shows another host key type, compare against the matching public host key on your server.

   ```bash
   sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```

Leave **Encrypt files on the server** enabled to store uploads as encrypted `.age` files. Paired clients decrypt them with the camera's private key. Keep an encrypted backup under **Settings → Settings backup → Export settings** before reinstalling the app or replacing the key. Old recordings still require the key used when they were uploaded.

### 3. Allow the SSH tunnel for live view

If **Accept commands via SSH** is enabled, the camera creates a reverse SSH tunnel to the server. The camera uses the server's loopback port `8822`, and clients connect to that port through SSH. Keep `8822` bound to loopback and closed to external traffic.

On the server, add the following block at the end of `/etc/ssh/sshd_config`, or update the existing block for your camera user. Match the account and port you entered on the phone. [OpenSSH server options](https://man.openbsd.org/sshd_config.5)

```text
Match User camera
    AllowTcpForwarding yes
    GatewayPorts no
    PermitListen localhost:8822
    PermitOpen 127.0.0.1:8822 localhost:8822
    ClientAliveInterval 30
    ClientAliveCountMax 3
```

Validate the configuration before reloading it. Keep your current SSH session open while you check the camera connection.

```bash
sudo sshd -t && sudo systemctl reload ssh
```

For another camera on the same server, choose a different control port, such as `8823`. Give each camera its own key, copy its generated `authorized_keys` line, and allow the second port in the applicable `PermitListen` and `PermitOpen` settings.

### 4. Start monitoring and test it

1. Open **Settings → Camera and motion detector**. Give the camera a name and choose the lens and phone position. Under **Recording**, check **Record video (MP4)** and pick the video quality, clip length, and whether to record sound. Pre-recording can include a few seconds before motion. Tap **Apply** on the main screen if prompted after changing recording settings.
2. On the main screen, tap the camera icon (**Start monitoring**). Use the shield icon to turn on **Recording on motion** if it is off.
3. Walk in front of the camera and watch the motion bar below the preview. Let the clip finish, then check for the recording on the phone and for an upload in the server folder. If you enabled remote control, check that its state is **online**.
4. Adjust **Sensitivity** if normal movement is missed or an empty scene keeps triggering events. Start with the default recording settings and change one setting at a time.
5. For screen-off monitoring, keep the phone charged and set SSH Camera's Android battery usage to **Unrestricted** where available. After a phone reboot, open the app and tap **Start monitoring** again.

If the server goes offline, the phone queues files within its configured storage limit and retries when the connection returns.

## Pair a client

### Another Android phone

1. On the camera phone, open **Settings → Client phone → Show QR code**.
2. On the second phone, open SSH Camera in **Client** mode, tap **Scan the camera’s QR code**, and scan the code directly from the camera phone.
3. Select your camera and tap the play button for live view. To watch a saved clip, select a snapshot from **Recent snapshots**, wait for the download, and tap **Open video**.

The QR code carries the private SSH key and connection details. Show it only to a device you trust.

### Windows, macOS, or Linux

1. On the camera phone, open **Settings → Client phone → File for a computer**. Keep the suggested password or enter your own with at least eight characters.
2. Tap **Send the file**, then transfer the `.sshcam` file to your computer. Keep the pairing password separate from the file.
3. Open SSH Camera on the computer. If offered, skip the settings backup prompt for a fresh setup. Click **Add a camera → Choose a file…**, select the `.sshcam` file, enter the password shown on the camera phone, and click **Add**.
4. Click the play button for live view or **Load video** beside a snapshot to retrieve a clip. **Open video** launches the computer's default player.

The native clients can show uploaded recordings with remote control disabled. To add live view and camera controls later, enable the SSH tunnel and pair the client again.

## Optional notifications

On the camera phone, open **Settings → ntfy notifications**. Turn on **Send notifications**, enter `https://ntfy.sh` or your own ntfy server, and tap **Generate a random topic**. Subscribe to the same server and topic in the ntfy app on your viewing phone, then tap **Send a test notification** on the camera phone. [ntfy subscription guide](https://docs.ntfy.sh/subscribe/phone/)

Camera alerts are sent during armed monitoring. Anyone who knows a public topic name can subscribe, so keep the topic private or use a server with access controls. **Attach snapshot preview** sends a reduced JPEG to the ntfy server when enabled.

## Optional browser access

On an iPhone, iPad, or other device with a browser, you can use the camera's live view and controls through HTTPS. First make sure the SSH tunnel is online. Install Caddy on the SSH server, point a domain name at that server, and make TCP ports `80` and `443` reachable for the example below. [Caddy installation](https://caddyserver.com/docs/install) · [Automatic HTTPS prerequisites](https://caddyserver.com/docs/automatic-https#hostname-requirements)

Add this site to `/etc/caddy/Caddyfile`. Replace `camera.example.com` with your domain and `8822` with the camera's control port. **Settings → Remote control → Copy instructions** also generates a matching example.

```caddyfile
camera.example.com {
    redir /kitchen /kitchen/
    handle_path /kitchen/* {
        reverse_proxy 127.0.0.1:8822 {
            flush_interval -1
        }
    }
}
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

Open the HTTPS address for your camera, such as `https://camera.example.com/kitchen/`. At the browser's login prompt, enter any username and use the camera's **Access token** as the password. Find the token under **Settings → Remote control** on the camera phone.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Android says **App not installed** | Check that the phone runs Android 7.0 or later. An installed build signed with a different key can block an update. Export settings and keep the backup password before uninstalling a previous build. |
| **SSH key rejected** | Check that **User** matches the server account and that the matching public key is a single entry in its `authorized_keys`. Check the file's owner and the permissions on `.ssh` and `authorized_keys`. |
| **Cannot write to the folder** | Check the upload path shown in **Test connection** and make sure the camera account owns the folder or has permission to write to it. |
| **Server key has changed** | Confirm the new fingerprint with the server administrator. Use **Forget server key** and reconnect after you have verified the change. Re-pair clients that still have the old key. |
| **Server unreachable** | Check the SSH host and SSH port from the device's current network. For a local server, grant Android local network access if prompted. |
| **Camera offline** or forwarding rejected | Check that monitoring is running and **Remote control** is online on the camera phone. Verify that the app, the key entry, and the SSH server rules all use the same control port. |
| **Live view works but no recordings appear** | Arm the camera with the shield, confirm SFTP upload is enabled, trigger motion, then wait for the clip to finish and upload. For an immediate test, use **Take a snapshot**. |
| **The client cannot decrypt a recording** | Check that the client is paired with the camera key that encrypted that recording. Older files may need a key from an earlier backup. |
| **The desktop JAR fails to open** | Run it from Terminal with `java -jar`. Match the JAR and Java to your operating system and CPU, and check that `java -version` reports 17 or later. |
