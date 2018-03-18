The General Purpose Input-Output of the Raspberry Pi 3 model B is composed of 26 pins. <br>
From the Raspberry Pi [documentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/gpio/README.md):
GPIO pins can be configured as either general-purpose input, general-purpose output or as one of up to 6 special alternate settings, the functions of which are pin-dependent. <br>
<img src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/gpioPI3.png"></img><br>
The chip integrated into the Raspberry Pi 3 is the BCM2835 Broadcom chip, you can find [here](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/BCM2835-ARM-Peripherals.pdf) (at page 89) the peripheral specification.

Then we focused our attention on how to manage the GPIO using ARM Assembly and we received a big help from the book "Introduction to Computer Organization, ARM Assembly Language Using the Raspberry Pi" by Robert G. Plantz. You can find [here](http://bob.cs.sonoma.edu/IntroCompOrg-RPi/chp-gpio.html) the part about the GPIO.
From it, we learned how the memory access works and how to configure and use GPIO pins in ARM Assembly.

<h3>Memory access</h3>
Direct accessing of the peripheral address space is not possible from an application program. Linux provides  <code>/dev/mem</code>, a character device file that is an image of the main memory of the computer. It's not safe to enter and make changes to this file because you can touch every portion of the memory, not only the one regarding the GPIO.
Because of this, it's possible to enter it only as <code>root</code>. In Raspbian there is a device file called <code>/dev/gpiomem</code> that allows you to enter only the GPIO portion of the memory and so it can be accessed also by normal users. <br>In our 32 bit implementation we only used this image except for the last program, (<a href="https://github.com/elisa2995/RaspberryGPIOPolling/tree/master/LabDistanceSensor">DistanceTimer</a>). In that program we need to enter not only the GPIO memory area but also the one related to the System Timer, so we used <code>/dev/mem</code>. Instead in the 64 bit implementation we always access <code>/dev/mem</code>. <br>
To be able to use the memory you have first to open the device file and then map the portion of memory that you need. You have to use:
<ul>
<li><a href="http://man7.org/linux/man-pages/man2/open.2.html"><code>int open(const char *pathname, int flags)</code></a><br> which opens the file specified by <code>pathname</code> and returns a file descriptor, a non-negative integer number  that can be use subsequenquently for others system calls. <code>flags</code> specifies the open mode (read/write/read and write/...) in which you want to open the file.</li>
<li><a href="http://man7.org/linux/man-pages/man2/mmap.2.html"> <code>void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset)</code></a><br> which creates a new mapping in the virtual address space of the calling process. This function takes in input 6 parameters:
<ol>
<li><code>address</code> the address at which the mapping has to start (if NULL the kernel decides autonomously where to start it)</li>
<li><code>length</code> the number of bytes in memory that we want to map (it has to be a multilple of a virtual page size)</li>
<li><code>prot</code> the level of protection of the mapping</li>
<li><code>flags</code> specifications for the mapping</li>
<li><code>fd</code> file descriptor returned by open</li>
<li><code>off_t</code> address in memory where to start the mapping</code></li>
</ol></li>
</ul>
This function returns the memory address of the mapped memory. <br>
At the end of the program it is important to unmap the mapped memory and close the device file. To do so we used the functions:
<ul>
<li><a href="http://man7.org/linux/man-pages/man2/mmap.2.html"><code>int munmap(void *addr, size_t length)</code></a><br> in which you specify the memory address where to start unmapping and how many bytes you have previously mapped </li>
<li><a href="http://man7.org/linux/man-pages/man2/close.2.html"><code>int close(int fd)</code></a><br> which closes the file descriptor, so that it no longer refers to the file and may be reused</li>
</ul>

<h3 id="pinSetting">GPIO pin setting</h3>
(Refers to Broadcom <a href="https://www.raspberrypi.org/app/uploads/2012/02/BCM2835-ARM-Peripherals.pdf">documentation</a>)<br>
<img src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/BCM_GPIOregs.jpg"></img><br>
To use a GPIO pin you first have to assign to it a functionality (input/output/alternate function). 
Functionalities of the pins are saved into the first GPIO registers, called GPFSEL0-GPFSEL5, in which 3 bits are dedicated to each pin. To assign a functionality, you have to enter the GPIO register in which the pin has its 3 bits and change them to the code of the functionality you want to have.
After the configuration, if your GPIO pin is an output one, you can set its level, manipulating the GPIO registers GPSET0-GPSET1 and GPCLR0-GPCLR1. In these registers, one bit is dedicated to each pin: writing 1 you set the level of the pin to high(GPSETn) or low(GPCLRn) while writing 0 you don't do anything (in this way you prevent changing the level of a pin that you are not using).
If you want to read the level of a GPIO pin, usually an input one, you can access GPIO registers GPLEV0-GPLEV1, in which there is a bit for each GPIO pin. A 1 indicates that the level of the pin is high, whereas a 0 says that the level is low. 
 

<h3>Our programs</h3> 
We created different programs that uses the GPIO to study the polling:
<ul>
<li>LabButtonCounter</li>
<li>LabButtonLED</li>
<li>LabDistanceSensor</li>
</ul>
