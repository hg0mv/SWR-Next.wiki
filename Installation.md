# Installation

SWR Next needs no installation and no extra libraries. Download the package for your system from the **Releases** page.

## Windows (10 and 11)

1. Unzip `swrnext-<version>-windows-x64.zip` into any folder.
2. Connect the FT-891 by USB. In **Device Manager → Ports (COM & LPT)** two *Silicon Labs CP210x* ports appear. The **Enhanced COM Port** is the CAT port; note its number (for example `COM3`).
   If the ports are missing, install the CP210x driver from Yaesu or Silicon Labs.
3. Start `swrnext.exe` once and close it. This creates the settings file `%APPDATA%\swrnext\swrnext.conf`.
4. Open the settings file in Notepad and set your port and speed:
   ```
   port=COM3
   baud=38400
   ```
5. Start the program again.

Windows SmartScreen may warn on the first start because the program is not signed: click **More info → Run anyway**.

## Linux

```
tar xzf swrnext-<version>-linux-x86_64.tar.gz
cd swrnext-<version>-linux-x86_64
./swrnext --demo        # try it without a radio
./swrnext
```

- The settings file is `~/.config/swrnext/swrnext.conf`.
- The FT-891's Enhanced port is usually `/dev/ttyUSB0`.
- Your user must be in the `dialout` group:
  ```
  sudo usermod -aG dialout $USER
  ```
  Then log out and in again.

## Radio setup (FT-891)

| Menu | Setting |
|---|---|
| 05-06 CAT RATE | the same as `baud=` (default 38400) |
| 05-07 CAT TOT | 100 msec or longer |
| 05-08 CAT RTS | ENABLE |

Switch off any antenna tuner before measuring, otherwise you measure the tuner, not the antenna. A CAT-controlled tuner (FC-50) is switched off automatically during the sweep and restored afterwards.

Digital-mode interfaces that pass the FT-891's own USB port through (for example the Digirig DR-891) work the same way: use the radio's Enhanced COM port.

## Building from source

```
sudo apt install build-essential libx11-dev       # Linux
make

sudo apt install mingw-w64 zip                    # Windows, cross-compiled on Ubuntu
make windows
```

The Windows build can be tried under Wine; map the radio port first:

```
ln -s /dev/ttyUSB0 ~/.wine/dosdevices/com3
wine swrnext.exe
```

With Hamlib support (Linux only): see [[Hamlib]].