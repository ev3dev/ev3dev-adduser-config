ev3dev-adduser-config
=====================

This Debian package changes the default settings of `adduser` in ev3dev. New users
are added to the groups that they need to use motors, sensors, sound, Bluetooth
and other hardware.

The changes are in [debian/transform](debian/transform). They are made to Debian's
`/etc/adduser.conf` when the package is built, so build the package again for each
new Debian release.
