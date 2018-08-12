# Ubuntu 18 Setup

### Move Show Applications icon to top

Run below command in terminal

```
gsettings set org.gnome.shell.extensions.dash-to-dock show-apps-at-top true
```

* https://medium.com/@amritanshu16/move-show-applications-button-to-top-of-the-dock-in-ubuntu-17-10-5530beeaeef2

### Screen Tearing

Create file /etc/X11/xorg.conf.d/20-intel.conf with the following content 

```
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "TearFree"    "true"
EndSection
```

* https://www.pcsuggest.com/fix-linux-screen-tearing/
* https://learnubuntumate.weebly.com/screen-tearing-on-intel-graphics.html