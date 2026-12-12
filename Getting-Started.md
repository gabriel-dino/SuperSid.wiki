## Download and run

Get the package for your device from the release page. [Super Sid 1.7.0 downloads](https://github.com/gabriel-dino/SuperSid/releases/tag/1.7.0)

| Platform | What to do |
| --- | --- |
| Windows x64 | Run `SuperSid-1.7.0-Windows-x64.exe`. The single executable includes the LÖVE runtime. |
| Android ARM64 or ARMv7 | Install `SuperSid-1.7.0-Android.apk`, then open **Super Sid**. The signed APK uses the same app ID and signing key as earlier releases. |
| Linux x86_64 | Download the AppImage, make it executable, then run it. |

```sh
chmod +x SuperSid-1.7.0-Linux-x86_64.AppImage
./SuperSid-1.7.0-Linux-x86_64.AppImage
```

If your Linux system cannot mount AppImages through FUSE, run `./SuperSid-1.7.0-Linux-x86_64.AppImage --appimage-extract`, then `./squashfs-root/AppRun`.

To run from source, install LÖVE 11.5 and open the folder containing `main.lua` with `love .`. On Windows, the source folder includes `play.cmd`. [Source instructions](https://github.com/gabriel-dino/SuperSid#play)

## Your first trail

1. Select **Let's adventure** on the main menu.
2. Walk or jump over gaps, collect coins and reach the finish flag. Jump onto enemies to stomp them or spend fireballs to shoot them.
3. Use raised platforms to collect extra coins. On the original 25 trails, climb from the ground to the first tier, then jump to the second. Both jumps are reachable with standard gear.
4. Open **The trail** to revisit unlocked levels, or **Shop** to spend your coins.

## Progress and saves

- The game saves during play and when you pause, shop, finish or quit. **Continue adventure** resumes from the current level's checkpoint if you reached it.
- Retries are unlimited. Collected pickups stay collected on a retry. A heart restores one missing heart and stays on the trail while you're at full health.
- If you finished the original 25-level campaign, your existing save continues at level 26 with your coins and gear.
- On Windows, saves are usually in `%APPDATA%\LOVE\hero-supersid`. The `progress.bak` file can be used to recover a damaged save.

See [Controls](Controls) and [Worlds and Levels](Worlds-and-Levels) for more about playing.
