## Q & A

***Attention:*** 

LDAC will only work when PulseAudio is the audio source and your headphone or speaker is the output (as an audio sink) because we don't have an LDAC decoder library.

### Which codec am I using?
**Updated on Fri, 15 Feb 2019 21:47:08 +0800 :**

You can check the current codec in use with `pactl` that lists the sink and source codecs using the following commands:

```bash
pactl list sinks | grep -e bluez -e a2dp_codec
pactl list sources | grep -e bluez -e a2dp_codec
```

### Can I choose the codec to use?
**Updated on Fri, 15 Feb 2019 21:47:08 +0800 :**

Yes.

1. Build & install the latest pulseaudio-modules-bt from git.
2. Install bluez >= 5.51 / Build & install the latest bluez from git.
3. Edit `bluetooth.service`, append `-E` to `/usr/lib/bluetoothd`; Run `systemctl daemon-reload` to implement the changes.
```ini
# /usr/lib/systemd/system/bluetooth.service
[Unit]
Description=Bluetooth service
Documentation=man:bluetoothd(8)
ConditionPathIsDirectory=/sys/class/bluetooth

[Service]
Type=dbus
BusName=org.bluez
ExecStart=/usr/lib/bluetoothd -E
NotifyAccess=main
#WatchdogSec=10
#Restart=on-failure
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
LimitNPROC=1
ProtectHome=true
ProtectSystem=full

[Install]
WantedBy=bluetooth.target
```
4. Restart bluetooth, pulseaudio
5. Select codec profile in PA device/card profiles menu (Or, use command `pactl set-card-profile`)

------
No, A2DP codec is chosen by bluez. Though the order of codecs is declared in this module, it is arranged by quality of codec(LDAC > APTX HD > APTX > SBC). It means if your device support APTX, LDAC and SBC, bluez will choose LDAC codec as primary codec.

### Bitrate of LDAC

|abrQualityModeID|LDAC encoding quality ⬇ \| Input PCM frequency ➡|48khz, 96khz|44.1khz, 88.2khz|
|---:|---|---|---|
|0|High Quality|990kbps|909kbps|
|1|Standard Quality|660kbps|606kbps|
|2|(ABR only)|492kbps|452kbps|
|3|(ABR only)|396kbps|363kbps|
|4|Mobile use Quality|330kbps|303kbps|

LDAC Adaptive Bit Rate (ABR) mode detects the transmission/signal quality and chooses the highest LDAC encoding quality possible.

### Are there any plans to upstream this into Pulseaudio?

No. Check [#1](https://github.com/EHfive/pulseaudio-modules-bt/issues/1#issuecomment-446947961).

------
They have remaining work to do before I can post all changes to PulseAudio.

Legacy:

I will wait for Pali Rohár who is working on adding APTX support into Pulseaudio. You can check on the progress in the pulseaudio-discuss maillist. I will not join the discussion about LDAC before they have decided on a solution regarding how to incorporate the codec into Pulseaudio. My poor English is also a barrier.
