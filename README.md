# Rubble Line

A multiplayer war shooter for Windows and Linux. Two teams of up to 15, the Ochre Guard and the Teal Corps, fight over three pump stations in a flooded valley. Bots fill the empty places, so you can also play alone.

- **Nearly everything breaks.** Walls, roofs, bridges and the ground. Walls that lose their support fall.
- **The water is a weapon.** Hold two stations and you can raise or drain it. Low water opens the riverbed and tunnels, high water floods them.
- **Build and support.** Sandbags, steel plates and ramps. Revive teammates who are down.
- **Jeeps, a light tank and artillery** for each team.

![Crossing the bridge to a pump station below the dam](screenshots/1.jpg)

![A satchel charge opens up a house in the village (staged picture)](screenshots/2.jpg)

## Download

**[Get the latest version](https://github.com/justlinuxnoob/rubble-line-releases/releases/latest)**

| System | File |
|---|---|
| Windows | [RubbleLine-windows-x86_64.zip](https://github.com/justlinuxnoob/rubble-line-releases/releases/latest/download/RubbleLine-windows-x86_64.zip) |
| Linux | [RubbleLine-linux-x86_64.tar.gz](https://github.com/justlinuxnoob/rubble-line-releases/releases/latest/download/RubbleLine-linux-x86_64.tar.gz) |

> **The Windows build is untested.** It is made on Linux and has never been started on a Windows computer. If it does not work, please [open an issue](https://github.com/justlinuxnoob/rubble-line-releases/issues).

## Install

**Windows**

1. Download the zip, right-click it and choose Extract All.
2. Open the `RubbleLine` folder and run `rubble-line.exe`.
3. The program is not signed, so Windows may say it does not know it. Choose More info, then Run anyway.

**Linux**

```
tar xzf RubbleLine-linux-x86_64.tar.gz
cd RubbleLine
./rubble-line
```

The first launch checks your computer and picks a graphics preset. You can change it in Settings.

To check a download, compare it with `SHA256SUMS.txt` on the release page: `sha256sum -c --ignore-missing SHA256SUMS.txt` on Linux, `Get-FileHash <file>` in Windows PowerShell.

## Play with friends

Everyone needs the same version. It is shown at the bottom of the menu.

**Host**

1. Type your name and press **Host Game**. You are in, with bots.
2. On the same network, friends join with your computer's local address (Windows: `ipconfig`, Linux: `ip addr`; it looks like `192.168.1.20`).
3. Over the internet, forward **UDP port 47800** to your computer in your router and allow the game in your firewall. Friends join with your public address.

**Join**

1. Type your name, then the host's address and port (47800 unless the host says otherwise).
2. Press **Join Game**. You can join in the middle of a match.

**Server without a player:** run `rubble-line-server` (`rubble-line-server.exe` on Windows). Options are in `PLAY.txt`.

## How to win

Each pump station you hold gives 1 point every 5 seconds, and every kill gives 1 point. The first team to 500 wins, or the team ahead after 15 minutes.

## Controls

| Key | Action |
|---|---|
| W A S D | Move or drive |
| Shift, Ctrl, Space | Sprint, crouch, jump or climb |
| Left and right mouse | Fire, aim |
| 1 to 8, mouse wheel | Carbine, rocket, satchel, tool, sandbags, steel, ramp, artillery |
| Q | Back to the last thing you held |
| R | Reload |
| G | Set off your satchels |
| E | Revive, get in or out of a vehicle, raise the water |
| V | Drain the water |
| X | Give up when you are down |
| Tab | Scores |
| F3 | Frame rate, ping and network figures |
| Esc | Menu |

## Minimum requirements

| | |
|---|---|
| System | 64-bit Windows 10 or 11 (untested), or 64-bit Linux with glibc 2.31 or newer (Ubuntu 20.04 and later) |
| Processor | 4 cores |
| Memory | 4 GB. The game itself uses about 0.6 GB |
| Graphics | A card or integrated chip with an up-to-date Vulkan driver and 1 GB of video memory |
| Disk | 200 MB |
| Network | About 10 KB/s for each player |

These are estimates. The game has only been measured on one computer (Intel i7-4790K, Radeon RX 5700, Linux). On a slower one, choose Low or Potato in Settings.

## Credits

Asset credits and third-party licences are in the download (`ASSETS.md`, `THIRD-PARTY-LICENCES.txt`).
