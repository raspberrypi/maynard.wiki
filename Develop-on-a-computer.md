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