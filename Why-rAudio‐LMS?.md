## Why LMS?

### Versatility of LMS

- Play from HDD, browse and play directly from folders without scanning.
- YouTube with personal API integration for playback.
- Tidal: browse albums, search, and play.
- Qobuz (similar to Tidal).
- Spotify.
- Deezer.
- CD player.
- Radio.

### NAS Integration
Local- Follow this repository to use your NAS or connect your Music Folder from PC with rAudio-LMS.
- [Tips for using rAudio and LMS](https://github.com/lovehifi/addraudio#tips-for-using-raudio-and-lms) (Add NAS,...)


Online - Want to enjoy music from your NAS using LMS-rAudio? Follow the guide in this:
- [LMS-BubbleUPNP lmsbub](https://github.com/lovehifi/lmsbub).
- [LMS-BubbleUPNP lmsbub9 - another version](https://github.com/lovehifi/lmsbub9).
- [Play your music on BubbleUPnP Server (Local or Internet) with rAudio](https://github.com/lovehifi/raudiobub)

## rAudio's Sound Strength

- rAudio excels in audio output.
- LMS plays everything it has to offer through rAudio.
- LMS acts as the server, while rAudio functions as the player, rendering audio for an optimal listening experience.

## How to Use
- Turn on UPNP in rAudio settings.
- LMS web interface at IP:9000.
- Play your music from **LMS to Squeezelite player** (support multi-player). All-in-one Pi.
- Select rAudio UPNP Player: Click on the rAudio UPNP player to select it for playback.
- Play your music, and LMS will auto-send the link to play on rAudio UPNP.
- LMS supports direct folder playback. To scan (displaying cover art), add folders to be scanned.

## Use Tidal

- In LMS, go to Server menu, Basic Settings, and choose mysqueezebox.com.
- Add your mysqueezebox account (Tidal should be added beforehand). Tidal will appear with a logged-in status.

#### If you don't have an account yet:

- Previously, to link Tidal via mysqueezebox.com, you needed to use a VPN for a foreign location.
- If you don't have a mysqueezebox account, go to mysqueezebox.com, create an account, and add Tidal under Apps.
- You can use the Opera browser (with VPN enabled) to create a mysqueezebox.com account and add Tidal.
- Afterwards, use a regular browser to access mysqueezebox.com and log into Tidal.
- You only need to perform this setup once. If you change Tidal accounts, add it again.

## Apps for Control

- You can use the rAudio Android app.
- Alternatively:
  - For Android: Fully Kiosk Browser & Lockdown
  - For iOS: Kiosker: Fullscreen Web Kiosk

- Add your device's IP, for example: 192.168.1.2:9000 or raudio.local:9000.
- These apps allow displaying a fixed webpage. Once added, it's readily available on subsequent launches (full screen).
- Each time you open the app, it displays the LMS Material interface.
- LMS Interface + Kiosk = App Control

#### Enhance Your Experience

You can install this setup on an Android box to turn your TV screen into a display for your Pi.
>

-----------
## App Control for LMSrAudio
![Screenshot](https://raw.githubusercontent.com/lovehifi/addraudio/main/App_RuneAudio.jpg)
>
---------

### To play DSD via I2S DAC on Pi 4

1./ Active the DSDPlayer plugin on LMS.
>
2./ Setting File Types on LMS: DFF and DSF formats, select Disable - Not set to Native.
>
3./ Check the sound card number, run this command: 
>
> cat /proc/asound/cards
>
Sample: 
**0** [audioinjectorpi]: audioinjector-p - audioinjector-pi-soundcard

>
4./ If the card in use is number 0. Edit and assign 0 to -o hw:0 as follows:
>
> nano /opt/sq/sq.service
>
Sample:
ExecStart=/opt/sq/squeezelite64 -o **hw:0** -n SQ64-rAudio -s 127.0.0.1 -m 00:00:00:00:00:00 -W
>

>
Restart:
>
> systemctl daemon-reload && systemctl restart sq.service
>
> systemctl status sq.service

------------------------

>
### LMS Skin
[LMS modern-skin for LMS-rAudio](https://github.com/lovehifi/lms-modern-skin)
>
----------------------
>
### Radios playlist
>
> 
Here are 35 [Radios playlist](https://github.com/lovehifi/playlist-radio) files, with approximately 800 - 900 Music Radios.
You can add and listen to them using any program (phone, foobar2000, Pi, LMS...).
>
>
--------------------
### If you want to use Tidal Connect on rAudio, you can try it at this repository:
>
https://github.com/lovehifi/tidal-raudio
>
https://github.com/lovehifi/tidal-raudio-pi4
>
>

--------------
### LMS - Aprenderer UPnP/DLNA Renderer for rAudio
>
https://github.com/lovehifi/ap
>
------------------
### rAudio
>
https://github.com/rern/rAudio
>
https://github.com/rern/rAudio/releases
>
---------------------
>
### [LMS and Squeezelite (32bit) for rAudio (Arch Linux) Pi 2, Pi 3](https://github.com/lovehifi/raudiolms-32bit)
>
### [LMS and Squeezelite (64bit) for rAudio (Arch Linux) Pi 4](https://github.com/lovehifi/raudiolms-64bit)

>
-----------------------
## Build LMS-rAudio for Pi 2, Pi 3 and Pi 4
>
How to create a perfect and feature-rich Music Server-Player with a user-friendly, easy-to-use, and visually appealing interface, coupled with outstanding sound quality on your Raspberry Pi? Choose rAudio on the Arch Linux platform to turn this into a reality. (Pi 2, Pi 3, and Pi 4).
>
https://github.com/lovehifi/build-lms-sq-raudio
>
----------------
## [Tips for using rAudio and LMS](https://github.com/lovehifi/addraudio/blob/main/README.md#tips-for-using-raudio-and-lms)