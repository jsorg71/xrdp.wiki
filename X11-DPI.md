GDK_SCALE GDK_DPI_SCALE or XCURSOR_SIZE

GTK
GTK apps on startup look for GDK_SCALE and GDK_DPI_SCALE

GDK_DPI_SCALE
This is float value
to get the value
gsettings get org.gnome.desktop.interface text-scaling-factor
to set the value
gsettings set org.gnome.desktop.interface text-scaling-factor 1.5
also, xft.dpi is set in ~/.Xresources
to get the value
xrdb -query
to set the value
echo 'Xft.dpi: 192' | xrdb -override -

GDK_SCALE
This is integer value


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
