<p align="center">
  <img src="images/zclone.png" width="100%" alt="ZClone — Multiple Roblox sessions. One Android phone.">
</p>

<p align="center">
  <strong>Free Android prerelease</strong> &nbsp; · &nbsp; Android 10+ &nbsp; · &nbsp; ARM64 &amp; ARMv7 &nbsp; · &nbsp; 19.8 MiB
</p>

<p align="center">
  <a href="https://github.com/MUshihara/ZClone/releases/download/v1.0.0-rc4/ZClone-1.0.0-rc4-debug.apk"><img src="images/download.png" width="316" alt="Download ZClone 1.0.0-rc4 APK"></a>
</p>

<p align="center">
  <a href="#inside-zclone">Screenshots</a> &nbsp; · &nbsp;
  <a href="#first-launch">Setup guide</a> &nbsp; · &nbsp;
  <a href="https://github.com/MUshihara/ZClone/releases/tag/v1.0.0-rc4">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/MUshihara/ZClone/issues/new">Report a bug</a>
</p>

## Inside ZClone

Give each Roblox profile its own name, game destination, and recovery settings. Start one profile or launch a saved group, then switch between players from the **Sessions** dashboard.

<p align="center">
  <a href="images/instances.png"><img src="images/instances.png" width="32%" alt="Instances in dark mode with four sample profiles and a Launch a group shortcut"></a>
  <a href="images/tools.png"><img src="images/tools.png" width="32%" alt="Tools in light mode showing Multi Open, Auto recovery, Auto clicker, live previews and RAM limits"></a>
  <a href="images/settings.png"><img src="images/settings.png" width="32%" alt="Settings in dark mode showing appearance, starting view, controls and background sessions"></a>
</p>

<p align="center"><sub>RC4 interface rendered with sample profiles and simulated connection status. Select a screen to enlarge it.</sub></p>

| What you want to do | Where to go |
| :--- | :--- |
| **Start a group** | **Instances → Launch a group** · Pick profiles and a game. Add a Job ID to request a specific server. |
| **Recover a session** | **Instances → ⋯ → Auto recovery** · Restart after a detected crash. Enable **Auto rejoin** separately for recognized disconnects. |
| **Watch several players** | **Sessions** · Tap **Open** beside a preview to control that player. Lower the preview rate in **Tools → Live previews** to reduce redraws. |
| **Choose what happens when you leave** | **Tools → Auto clicker** · Ask every time, stop tapping, or keep an active timer running when you collapse the player. |
| **Make it yours** | **Settings → Appearance** · Follow the system theme or choose light or dark. Change the starting tab under **Starting view**. |

## First launch

> [!WARNING]
> **RC4 is a debuggable test build.** An authorized debugging computer can access app data. Use a test device and test accounts. This build also accepts an additional Roblox signing certificate whose publisher is unconfirmed. Install Roblox from a trusted source.

1. **Install ZClone.** Get the [Android APK](https://github.com/MUshihara/ZClone/releases/download/v1.0.0-rc4/ZClone-1.0.0-rc4-debug.apk) and open it on your phone. Roblox is installed separately from [Google Play](https://play.google.com/store/apps/details?id=com.roblox.client).
2. **Choose your settings.** Tap **Continue** to review silent notifications and background usage, or **Skip** to explore first. You can return to **Settings → Setup guide** anytime.
3. **Connect controls.** On Android 11+, open **Settings → Controls** on trusted Wi-Fi. Follow the steps below to pair the phone. Android 10 requires an authorized USB debugging computer for setup.
4. **Start small.** Open **Instances → Add**, create one profile, and tap **Start**. Complete sign-in inside Roblox. Check **Performance** before adding more sessions.

<details>
<summary><strong>Wireless setup · Android 11 and later</strong></summary>

Pairing grants Android shell access so ZClone can start its controls helper. Stop all sessions before pairing.

1. From ZClone’s **Controls** screen, tap **Open Developer options**.
2. Enable **Wireless debugging** and choose **Pair device with pairing code**.
3. Keep the dialog open. Swipe down and enter the six digits in ZClone’s silent notification. Never share the code.
4. Wait for **Connected successfully** in ZClone. Turn off Wireless debugging and forget unused temporary pairings afterward.

If notifications are disabled, use **Other pairing methods → Pair in split screen**.

</details>

<details>
<summary><strong>Android accepted the code, but controls are offline</strong></summary>

Android can accept a code before the controls helper is ready. Return to **Settings → Controls → Check controls now**. If the port is still in use, restart the phone and pair again with a new code. Upgrading, rebooting, or clearing app data may require reconnecting.

</details>

<details>
<summary><strong>Updating from Instance Hub or an earlier ZClone build</strong></summary>

ZClone is the new name for Instance Hub Normal. Stop your sessions and install the APK over the existing app. If Android refuses the update, cancel it. Uninstalling or clearing storage can erase your profiles and game data.

</details>

<details>
<summary><strong>Download verification · SHA-256</strong></summary>

File: `ZClone-1.0.0-rc4-debug.apk`

```text
7b4e70ff3af317d48827ca44f6ef235dd0524dad728a8e54709dad6338e0bb97
```

The APK is the installable file. GitHub’s automatic ZIP and TAR archives contain repository documentation and images only.

</details>

## Help improve the next build

[Open an issue](https://github.com/MUshihara/ZClone/issues/new) with your Android version, ZClone version, the steps you took, and what happened. Crop personal information out of screenshots. **Never post passwords, cookies, pairing codes, or account details.**

---

<p align="center">
  <strong>ZClone</strong> &nbsp; · &nbsp; <a href="https://github.com/MUshihara/ZClone/releases">All releases</a> &nbsp; · &nbsp; <a href="https://github.com/MUshihara/ZClone/releases/tag/v1.0.0-rc4">Third-party notices</a>
  <br>
  <sub>Independent project, unaffiliated with Roblox Corporation. Follow each experience’s rules. Server access and session recovery depend on Roblox and your device.</sub>
</p>
