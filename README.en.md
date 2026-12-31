<p align="right"><a href="README.md">Français</a> · <b>English</b></p>

<h1 align="center">CarPlay and Android Auto navigation<br>on the VW Tiguan digital cockpit (2016-2020)</h1>

<p align="center"><b>For the pre-facelift Tiguan, MIB2 Standard, 8-inch centre screen</b><br>Your phone's map between the two dials, with engine info, timers and a touch menu</p>

<p align="center"><img src="images/en/daily.png" alt="The phone's map between the two dials" width="100%"></p>

<p align="center">
  <a href="https://www.paypal.me/callmehayums"><img src="images/en/support.png" alt="Support the project with PayPal" width="520"></a>
  <br><br>
  <a href="https://discord.gg/gAr964KJsX"><img src="images/en/discord.png" alt="A question or a problem? Come to Discord" width="520"></a>
</p>

<p align="center">
  <a href="https://github.com/Hayumss/VW-Tiguan-MIB2-CarPlay-Android-Auto-Digital-Cockpit/releases/download/v2.0-test/RQL-Tiguan-SD-card-2.0-TEST-EN.zip"><img src="https://img.shields.io/badge/Download%20RQL%20Tiguan%202.0%20(test)-1F6FEB?style=for-the-badge" alt="Download RQL Tiguan 2.0 (test)"></a>
</p>

<p align="center"><b><a href="docs/en/installation.md">Installation</a> · <a href="docs/en/troubleshooting.md">Troubleshooting</a></b></p>

> [!WARNING]
> **Test version: not tried in a Tiguan yet.** It has only been tested on a PC. Install it while parked. The first start is a trial: if something is wrong, restart without making it permanent and the radio should go back to stock.

> [!IMPORTANT]
> **Check your cockpit first: the Tiguan came with two different ones.** The year alone is not enough to tell.
>
> | Where are the temperature and fuel gauges? | Your cockpit | The version to use |
> |---|---|---|
> | **Inside the two dials** | 12.3-inch, the dials are always shown | **The one on this page** |
> | **As bars on the left and right, outside the screen** | The same as the Polo | **[The Polo version](https://github.com/Hayumss/VW-Polo-CarPlay-Navigation-Cluster-Virtual-Cockpit/blob/main/README.en.md)** (not tested in a Tiguan yet) |
>
> With the wrong version, the display is badly placed.

<p align="center"><sub>Pictures made on a PC with RQL's real display code, inside a drawn cockpit. The map and the figures are made up.</sub></p>

## Support the project

There is no company behind RQL. **Just one enthusiast and a Polo.**

I adapt RQL to other cars in my free time, and I give it to everyone: **no ads, no subscription, nothing locked.**

I ask for nothing in return. But if you like the project, a small donation really touches me and helps me keep going. **Every donation counts.**

<p align="center">
  <a href="https://www.paypal.me/callmehayums"><img src="images/en/support.png" alt="Support the project with PayPal" width="400"></a>
</p>

## A question, a problem?

**Come to Discord.** That's where I answer and help. Tell me your car, your radio version and what you see, with a photo if you can.

<p align="center">
  <a href="https://discord.gg/gAr964KJsX"><img src="images/en/discord.png" alt="A question or a problem? Come to Discord" width="400"></a>
</p>

## Which car

| | You need |
|---|---|
| **Car** | Pre-facelift VW Tiguan, roughly 2016 to 2020 |
| **Cockpit** | 12.3-inch digital cockpit (Active Info Display), with the temperature and fuel gauges inside the two dials |
| **Centre screen** | 8 inches |
| **Radio** | MIB2 Standard (Technisat), version `P0478T` or `P0480T` |
| **Navigation** | **Original Volkswagen navigation, required** |
| **Phone** | iPhone (CarPlay) or Android (Android Auto), with a USB cable |
| **SD card** | 32 GB at most, FAT32, empty |
| **First time only** | VCDS, its cable and a PC, to turn on the Green Menu |

**Not compatible:** MIB3, MIB2 High (9.2-inch screen), Delphi radios (version ending in `D`), analogue dials.

### Find your version

1. Turn the ignition and the radio on.
2. Hold **MENU** for 10 to 20 seconds, until a new menu opens.
3. Open **Software versions**.
4. Look at the end of the line starting with `MST2_`, for example `MST2_EU_VW_ZR_P0480T`.

## What RQL shows

On this cockpit the two dials are always shown. So everything sits between them, in large type. Revs and speed are not repeated: the dials already show them.

**Direction arrows**, with Apple Maps and Google Maps

<img src="images/en/arrows.png" alt="Arrow before a turn" width="100%">

**Run: power and timers**

<img src="images/en/run.png" alt="Run mode" width="100%">

<img src="images/en/curve.png" alt="Power curve" width="100%">

**Track: gear and timers**

<img src="images/en/track.png" alt="Track mode" width="100%">

<details>
<summary><b>Alerts, music and trip summary</b></summary>
<br>

<img src="images/en/alert-gearbox.png" alt="Gearbox hot alert" width="100%">

<img src="images/en/alert-turbo.png" alt="Turbo hot alert" width="100%">

<img src="images/en/music.png" alt="The title shows up when the music changes" width="100%">

<img src="images/en/summary.png" alt="Trip summary" width="100%">

</details>

## Progress

- [x] Displays drawn for the two-dial cockpit
- [x] Tested on a PC
- [x] Test version to download
- [ ] First test in a Tiguan

I don't have this cockpit: I drive a Polo. You have this car and want to help? Come to **[Discord](https://discord.gg/gAr964KJsX)** with your version and a photo of your cockpit.
