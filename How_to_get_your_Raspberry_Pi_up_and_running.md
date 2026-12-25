# How to get your Raspberry Pi up and running

## Requirements

- A Raspberry Pi
- An SD card
- An USB disk
- Internet access
- A PC (Windows, Mac, or Linux) with an SD card reader and an SSH client

## What do I have?

This is what I used, so your specific steps might look slightly different:
- [Raspberry Pi 2 Model B Rev 1.1](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
- [TP-Link USB WiFi Adapter TL-WN725N](https://www.tp-link.com/us/home-networking/usb-adapter/tl-wn725n/)(*)
- [Windows 11](https://www.microsoft.com/en-us/software-download/windows11)

(*) The USB WiFi adapter isn't essential. You can just plug the Raspberry into your router with an Ethernet cable.

## Steps

1. [Write the Raspberry Pi OS to the USB disk and bootfs to the SD card](#sd)
2. [First boot](#startup)
3. [Update and configure](#update)
4. [Backup](#backup)

## <a name="sd"></a>Write the Raspberry Pi OS to the USB disk and bootfs to the SD card 

*(From your PC)*

Download [Raspberry Pi Imager](https://www.raspberrypi.org/software/).

Install it and launch it.

<img width="852" height="602" alt="image" src="https://github.com/user-attachments/assets/a9ccdd69-b9d2-4593-9191-a921fc7cbf88" />

### Device

Select '*Raspberry Pi 2*' and click '*NEXT*'.

### OS

Select '*Raspberry Pi OS (other)*', '*Raspberry Pi OS Lite (32-bit)*' and click '*NEXT*'.

### Storage

Select your USB disk and click '*NEXT*'

### Customisation

- Hostname = '*mypi*'

- Capital city = '*Madrid (Spain)*'
- Time zone = '*Europe/MAdrid*'
- Keyboard layout = '*es*'
 
- Username = '*myuser*'
- Password = '*mypassword*'
- Confirm apssword = '*mypassword*'
 
- SSID = '*mywifi*'
- Password = '*mywifipassword*'
- Confirm apssword = '*mywifipassword*'
 
- Enable SSH = ON
- Authentication mechanism = Use password authentication
 
- Enable Raspberry Pi Connect = OFF

***DO NOT WRITE JET***

### APP OPTIONS

Click '*APP OPTIONS*'

- Play sound when finished = OFF
- Eject media when finiches = OFF
- Disable warnings = OFF
- Content Repository = '*Raspberry Pi (default)*'
- Raspberry Pi Connect for Organisations = OFF

### Writting

Click '*WRITE*'

Ciclk '*I UNDERSTAND, ERASE AND WRITE*'

### Copy bootfs to the SD card

Copy all files from the 'bootfs' partition on USB disk to the SD card.

## <a name="startup"></a>First boot

*(From your Raspberry Pi)*

Plug a monitor into the HDMI port, insert the SD card, connect the USB disk, and power it on. No keyboard or mouse required.

Give it a few minutes (it might restart a couple of times). You should see something like this:

```
Raspbian GNU/Linux 13 mypi tty1
My IP address in 192.168.1.99 fe80:ef73:9999:9999:9999
mypi login: _
```

Note the IP address.

You can now disconnect the HDMI cable. From here on out, we'll be using SSH to access it.

*(From your PC)*

Open your Command Prompt and run the SSH client like this:

```
ssh.exe mypi@192.168.1.99
```

> NOTE: In Windows, if you see this warning...
> 
> ``` 
> @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
> @    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
> @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
> IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
> Someone could be eavesdropping on you right now (man-in-the-middle attack)!
> It is also possible that a host key has just been changed.
> The fingerprint for the ED29959 key sent by the remote host is
> SHA256:MFKJ/n8PpDz9993hmTvr+NFAjE999n7K4LFW8zXPMTC.
> Please contact your system administrator.
> Add correct host key in C:\\Users\\fin392/.ssh/known_hosts to get rid of this message.
> Offending ECDSA key in C:\\Users\\fin392/.ssh/known_hosts:3
> Host key for 192.168.1.99 has changed and you have requested strict checking.
> Host key verification failed.
> ```
> 
> ...you just need to delete this file:
> 
> ```
> C:\> del  %USERPROFILE%\.ssh\known_hosts
> ```

If the following message is displayed...

```
The authenticity of host '192.168.1.99 (192.168.1.99)' can't be established.
ED29959 key fingerprint is SHA256:MFKJ/n8PpDz9993hmTvr+NFAjE999n7K4LFW8zXPMTC.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

...type '*yes*'.

If everything has gone well, you will be asked for the password of the user '*myuser*':

```myuser@192.168.1.99's password:```

After type the password, if this message is displayed...

```
Linux fin392pi 6.18.65+rpt-rpi-v7 #1 SMP Raspbian 1:6.18.65-1+rpt1 (2026-11-27) armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
myuser@mypi:~ $
```

...congrats, you're now logged into your Raspberry Pi!

## <a name="update"></a>Update and configure

Next, we need to config a few settings.

### 1. Switch from Dynamic (DHCP) to a Static IP

```
sudo nmcli con mod "netplan-wlan0-PANDORA" ipv4.addresses 192.168.1.111/24
sudo nmcli con mod "netplan-wlan0-PANDORA" ipv4.gateway 192.168.1.1
sudo nmcli con mod "netplan-wlan0-PANDORA" ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli con mod "netplan-wlan0-PANDORA" ipv4.method manual
```

```
sudo nmcli con down "netplan-wlan0-PANDORA" && sudo nmcli con up "netplan-wlan0-PANDORA"
```

You'll need to reconnect after this step, making sure to use the new static IP address:

```
ssh.exe myuser@192.168.1.99
```

### 2. Update the OS

Run these update commands first...

```
sudo apt update
sudo apt full-upgrade -y
sudo apt autoremove --purge -y
sudo apt clean
```
...and then reboot:

```
reboot
```

## <a name="backup"></a>Backup

It is highly recommended to create a backup of your SD card.

'*Win32 Disk Imager*' is a solid tool for this. You can grab it from their official website [win32diskimager.org](https://win32diskimager.org/).

---
