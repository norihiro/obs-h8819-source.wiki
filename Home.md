## Install guide
1. [Connection](Connection) - This article describes hardware setup how to connect REAC device to your computer.
2. [Release](https://github.com/norihiro/obs-h8819-source/releases) - Install the latest version of the plugin from this page.
3. OS-dependent setup
   - [macOS](Permission-macOS) - Configure permission.
   - [Linux](https://github.com/norihiro/obs-h8819-source#linux) - Configure permission.
   - [Windows](Install-Npcap) - Install npcap library.

## Configuring on OBS Studio
1. (Optional) [Global audio settings](https://github.com/norihiro/obs-h8819-source#configuring-as-a-global-audio-device) - This section describes how to configure REAC audio as a global audio. Please follow this step if you want to use this plugin as a global audio.
2. Add REAC source... As same as other sources, click `+` button on Sources list. Then, set ethernet device name and channels.

## Checking log files

Log file shows status of received and dropped packets.

For roughly every minutes, a line like below will be output to the log.
If there is no dropped packets, it is ok.
```
h8819[enp2s0] current status: 262144 packets received, 0 packets dropped
```
