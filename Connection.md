This figure shows an example to connect REAC devices and the computer running OBS with this plugin.

<p align="center">
<img src='physical-connection.svg' />
</p>

A REAC master device broadcasts audio data.

The plugin captures the broadcasted audio data.
It is recommended to have a dedicated ethernet device on your computer to capture REAC packets.
If your REAC device is connected to your LAN, your router or REAC device might cause malfunction.

You may have a REAC slave device such as S-1608.
The REAC slave device can receive and send audio data.
The audio data from the slave device will be received by the master device.

The network for REAC should have one REAC master device and 0 or 1 REAC slave device.
You may also connect REAC splitter device(s).
