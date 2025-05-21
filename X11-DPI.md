```
GDK_SCALE GDK_DPI_SCALE or XCURSOR_SIZE

GTK
GTK apps on startup look for GDK_SCALE and GDK_DPI_SCALE

GDK_SCALE
This is integer value
For mate
gsettings set org.mate.interface window-scaling-factor 1

GDK_DPI_SCALE
This is float value
to get the value gnome 3
gsettings get org.gnome.desktop.interface text-scaling-factor
to set the value gnome 3
gsettings set org.gnome.desktop.interface text-scaling-factor 1.5

to get the value for mate 1.24
gsettings get org.mate.font-rendering dpi
to set the value for mate 1.24
gsettings set org.mate.font-rendering dpi 96.0

also, xft.dpi is set in ~/.Xresources
to get the value
xrdb -query
to set the value
echo 'Xft.dpi: 192' | xrdb -override -

QT

Cursors
XCURSOR_SIZE env can be set to change the cursor size used
xsettings
org.gnome.desktop.interface cursor-size 24
xresources
Xcursor.size: 48

XSettings

XResources

XRandR

Desktop DPI vs per monitor DPI
xdpyinfo | grep reso
xrandr can show you mm per monitor which can use used to calculate DPI

Also good info here
https://wiki.archlinux.org/title/HiDPI

dconf watch /

Mate tweak changes this, used like GDK_SCALE
Gdk/WindowScalingFactor 2

Mate for DPI between ints
Xft/DPI         98304

```