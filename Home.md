# Maynard

Maynard is a desktop environment designed for the Raspberry Pi (but not limited to it) running on Wayland.

Maynard is far for complete, but it's already starting to take a nice shape. Its goals are being functional, light and pretty.<br />
Check a video of Maynard running on a PC:  <a href="https://www.youtube.com/watch?v=irrv8OA30Bs">YouTube</a>/<a href="http://people.collabora.com/~bari/rpi/maynard.webm">webm video file</a>; and of Maynard running on a Pi: <a href="https://www.youtube.com/watch?v=VPu_IMj9ZBI">YouTube</a>/<a href="http://people.collabora.com/~bari/rpi/maynard-pi.mp4">mp4 video file</a>.

1. [Install Maynard on Raspbian](http://raspberrypi.collabora.co.uk/maynard.html)
1. [Develop Maynard on a Raspberry Pi](Develop-on-a-Raspberry-Pi)
1. [Develop Maynard on your computer](Develop-on-a-computer)
1. [Issue tracker](https://github.com/raspberrypi/maynard/issues)

## FAQ

**Why a new desktop environment?**<br/>
Existing desktops are too heavy for a Raspberry Pi (KDE and Gnome) or they don't work on Wayland (LXDE).

**What is Wayland?**<br/>
Wayland is a protocol for a compositor to talk to its clients as well as a C library implementation of that protocol. Wayland is intended as a simpler replacement for X, easier to develop and maintain. See the <a href="http://wayland.freedesktop.org/">Wayland website</a>.

**What is Weston?**<br/>
Weston is the reference implementation of a Wayland compositor. The Weston compositor is a minimal and fast compositor and is suitable for many embedded and mobile use cases.

**Do you need EGL for smooth animations?**<br/>
No, Maynard doesn't use EGL.

**Can I run Maynard on other hardware?**<br/>
Sure, see the instructions on [how to run it on a normal computer](Develop-on-a-computer) for instance.

**Why this name?**<br/>
To fit in the Wayland/Weston theme. See <a href="http://en.wikipedia.org/wiki/Wayland,_Massachusetts">Wayland, MA</a>, <a href="http://en.wikipedia.org/wiki/Weston,_Massachusetts">Weston, MA</a>, and <a href="http://en.wikipedia.org/wiki/Maynard,_Massachusetts">Maynard, MA</a>.

**Who are the authors of Maynard?**<br/>
See the <a href="https://github.com/raspberrypi/maynard/blob/master/AUTHORS">AUTHORS</a> file.</p>

**Who sponsored Maynard?**<br/>
Mainly the [Raspberry Pi Foundation](http://www.raspberrypi.org/) and [Collabora](http://www.collabora.co.uk).