**Important: Remember to restart pulseaudio after installing!**

Before opening a new issue on this repository, if you experience problems using pre-compiled or outdated binaries/packages:

  1. First **search** the _existing_ [issues](https://github.com/EHfive/pulseaudio-modules-bt/issues)
  2. Contact the package maintainers of the repos below
  3. Build binaries/packages from latest sources yourself using the instructions on the repo README

## Arch
### AUR
 [libldac](https://aur.archlinux.org/packages/libldac/)

 [pulseaudio-modules-bt-git](https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/)

 [fdk-aac-free](https://aur.archlinux.org/packages/fdk-aac-free) alternative library for (LC-)AAC support 

### archlinuxcn repo
https://wiki.archlinux.org/index.php/unofficial_user_repositories#archlinuxcn

https://github.com/archlinuxcn/repo/tree/master/archlinuxcn/pulseaudio-modules-bt-git

```bash
sudo pacman -Sy pulseaudio-modules-bt-git libldac
```

## Ubuntu 19.10, 20.04
https://launchpad.net/~berglh/+archive/ubuntu/pulseaudio-a2dp
```bash
sudo add-apt-repository ppa:berglh/pulseaudio-a2dp
sudo apt-get update
sudo apt-get install libldac pulseaudio-modules-bt
```

## Ubuntu 18.04, 18.10, 19.04
https://launchpad.net/~eh5/+archive/ubuntu/pulseaudio-a2dp
```bash
sudo add-apt-repository ppa:eh5/pulseaudio-a2dp
sudo apt-get update
sudo apt-get install pulseaudio libavcodec58 libldac pulseaudio-modules-bt
```

## Nix
https://nixos.wiki/wiki/Bluetooth#Enabling_extra_codecs

https://github.com/NixOS/nixpkgs/tree/master/pkgs/applications/audio/pulseaudio-modules-bt ( [by adisbladis](https://github.com/EHfive/pulseaudio-modules-bt/issues/3#issuecomment-421677523) )

## Fedora

https://github.com/EHfive/pulseaudio-modules-bt/issues/68#issue-476430537

Note: On Fedora 30 and above, the package supports LDAC and AAC (via `fdk-aac-free`). Due to licensing restrictions, it doesn't support `fdk-aac` found in the non-free RPMFusion repos; you have to create your own build for that.

Enable the [RPMFusion](https://rpmfusion.org/Configuration) (free) repository.
Then install the package and restart Pulseaudio:

```bash
sudo dnf install pulseaudio-module-bluetooth-freeworld --allowerasing
pulseaudio -k
``` 

On Fedora Silverblue (rpm-ostree):

```bash
rpm-ostree override remove pulseaudio-module-bluetooth --install pulseaudio-module-bluetooth-freeworld
```

By https://github.com/gombosg

## Gentoo

https://packages.gentoo.org/packages/media-sound/pulseaudio-modules-bt

## openSUSE

https://github.com/EHfive/pulseaudio-modules-bt/issues/72#issuecomment-569095885