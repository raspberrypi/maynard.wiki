<p>Maynard is small enough that is can be easily developed on the Raspberry Pi itself.</p>

1. <a href="http://raspberrypi.collabora.co.uk/maynard.html">Install the packaged version of Maynard</a>.
1. Add this to <code>/etc/apt/sources.list.d/collabora-experimental.list</code>:
<pre>
# Source packages for Maynard.
deb-src http://raspberrypi.collabora.com wheezy wayland
</pre>
1. Install the development packages:
<pre>
sudo apt-get update
sudo apt-get install git
sudo apt-get build-dep maynard
</pre>
1. Get the code:
<pre>
git clone https://github.com/raspberrypi/maynard.git
</pre>
1. Compile Maynard (note that this is going to overwrite the Maynard copy installed from packages):
<pre>
cd maynard
./autogen.sh --prefix=/usr --libdir=/usr/lib/arm-linux-gnueabihf --libexecdir=/usr/lib/arm-linux-gnueabihf
make
sudo make install
</pre>
1. Launch Maynard as usual from outside X:
<pre>
maynard
</pre>

To revert to the packaged version of Maynard do:
<pre>
sudo apt-get install --reinstall maynard
</pre>