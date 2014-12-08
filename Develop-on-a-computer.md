Most of the Maynard development can be done on your computer without using a Raspberry Pi.

Install kdewallpapers. For instance, if you are on Debian or Ubuntu, do:
<pre>
$ sudo apt-get install kdewallpapers
</pre>

Setup the various paths you will need:
<pre>
$ cd ... # where you want this stuff to be
$ export PREFIX="$PWD/_inst" # where you want the installed stuff to be
$ export PKG_CONFIG_PATH=$PREFIX/lib/pkgconfig:$PKG_CONFIG_PATH
</pre>

Compile and install wayland:
<pre>
$ git clone git://anongit.freedesktop.org/wayland/wayland
$ cd wayland
$ ./autogen.sh --prefix $PREFIX
$ make install
$ cd ..
</pre>

Compile and install weston:
<pre>
$ git clone git://anongit.freedesktop.org/wayland/weston
$ cd weston
$ ./autogen.sh --prefix $PREFIX --disable-setuid-install
$ make install
$ cd ..
</pre>

Configure weston by adding this to <code>~/.config/weston.ini</code>, making sure to replace <code>$PREFIX</code> with the value set above (as the expanded full path. E.g. <code>/home/user/_inst/libexec/maynard</code>):
<pre>
[core]
modules=shell-helper.so

[shell]
client=$PREFIX/libexec/maynard
focus-animation=dim-layer
animation=zoom
</pre>

Compile and install maynard:
<pre>
$ git clone git://github.com/raspberrypi/maynard.git
$ cd maynard
$ ./autogen.sh --prefix $PREFIX
$ make install
</pre>

Launch maynard:
<pre>
./maynard
</pre>

## GTK opacity issue

There is an issue in GTK+ with the rendering of semi-transparent elements being messed up. See [GTK+ bug #727452](https://bugzilla.gnome.org/show_bug.cgi?id=727452) for details. If you compile your own GTK+ you also need the themes. To compile GTK+ and themes:
<pre>
$ git clone git://git.gnome.org/gtk+
$ cd gtk+
$ curl "https://bug727452.bugzilla-attachments.gnome.org/attachment.cgi?id=273425" | patch -p1
$ ./autogen.sh --prefix $PREFIX
$ make install
$ cd ..
$ git clone git://git.gnome.org/gnome-themes-standard
$ cd gnome-themes-standard
$ ./autogen.sh --prefix $PREFIX
$ make install
$ cd ..
</pre>