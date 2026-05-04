## Linux

```bash
ls -l /dev/disk/by-id/usb-*
USB_DRIVE=...
```

Download the `ghc-bench` ISO image and copy it directly to the USB drive:
```bash
ISO_IMAGE=https://github.com/sol/ghc-bench/releases/download/live-iso-image/ghc-bench-live-latest-x86_64.iso
sudo -v && curl -fL# $ISO_IMAGE | sudo dd of="$USB_DRIVE"
```
or
```bash
sudo -v && curl -fL# $ISO_IMAGE | sudo tee "$USB_DRIVE" > /dev/null
```
or
```bash
wget $ISO_IMAGE
sudo pv ghc-bench-live-latest-x86_64.iso -Yo "$USB_DRIVE"
```
or if you feel adventurous
```bash
sudo curl -fL# $ISO_IMAGE -o "$USB_DRIVE"
```