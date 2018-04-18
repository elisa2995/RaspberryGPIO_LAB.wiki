The aim of this laboratory is to learn how to use the GPIO of the Raspberry PI model B and evaluate effects of polling. Additional explaination for the setup can be found in this <a href="https://www.youtube.com/watch?v=k_40voY5WgE">video</a>.
<h3> Setup</h3>
First of all, it is necessary to install two different operating systems on the Raspberry Pi, one working at 32 bits and one at 64 bits. It's recommended to use two different SD cards.

You can install Raspbian as 32 bit OS, you can find it on the official website of <a href="https://www.raspberrypi.org/downloads/">Raspberry Pi</a>. You can watch this <a href="https://vimeo.com/90518800">video</a> to install it.
<br>
For the 64 bit OS, you can install Gentoo. The Bootable 64-bit Gentoo image for the Raspberry Pi 3, a step by step guide for its installation and the full documentation can be found at this Github <a href="https://github.com/sakaki-/gentoo-on-rpi3-64bit">repository</a>.
To install it you will have to take this basic steps:
- Reset your SD card with a tool like <a href="https://www.sdcard.org/downloads/formatter_4/#download">SD Formatter</a>
- Burn the image onto the SD card, you can use <a href="https://etcher.io/">Etcher</a>

When the boot is completed, you should verify to have on your OS a working version of the GNU Project Debugger (<a href="https://www.gnu.org/software/gdb/">GDB</a>) for debugging purposes. It is already installed on Raspbian, while on Gentoo you have to download a version of gdb (e.g. the last uploaded version 8.0 <a href="http://ftp.gnu.org/gnu/gdb/gdb-8.0.tar.gz">gdb-8.0.tar.gz</a>). To install it you have to go to the directory in which it is saved and run the following commands:
<ul>
<li><code>tar -xvvzf gdb-8.0.tar.gz</code></li>
<li><code>cd gdb-8.0</code></li>
<li><code>./configure</code></li>
<li><code>make</code></li>
<li><code>sudo make install</code></li>
</ul>
To work with the Raspberry Pi you can simply attach it to a monitor, a mouse and a keyboard but you can also work with it remotely from your laptop.

<h3> Working remotely with the Raspberry Pi</h3>
To work remotely with the board you can link it with an Ethernet cable to a modem; in this way you are able to access it exploiting the network protocol SSH.
If you use Linux you can use this protocol directly from the command line (ssh username@remoteIP), while if you are on Windows you can download <a href="https://www.putty.org/">PuTTY</a>, an SSH and telnet client. The default username and password can be found in the documentation of the OS running on the board (Raspbian: username=pi pwd=raspberry; Gentoo: username=demouser pwd=raspberrypi64).
<br>Moreover, you have to verify that SSH is enabled on your OS (for example it's disabled by default on Rasbian). You also have to find the IP address of the device and to do so you can use an Android app, <a href="https://play.google.com/store/apps/details?id=com.overlook.android.fing">fing</a>. 
If you decide to work remotely, you can either use a command line text editor or exploit the Secure File Transfer Protocol to transfer files from your laptop to the board, using a sftp client such as (<a href="https://filezilla-project.org/download.php">FileZilla</a>).
