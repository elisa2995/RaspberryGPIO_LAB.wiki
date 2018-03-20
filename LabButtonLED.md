In this part of the laboratory you will see a program implemented using ARM at 32bit, which switch on a LED each time a button is pressed and switch it off each time it is unpressed. With this program it will be possible to see the side effect of button bouncing.
The source code can be found <a href="https://github.com/elisa2995/RaspberryGPIO_LAB/tree/master/LabButtonLED">here</a>.
<h3>Setup</h3>
For the circuit setup you will need:
<ul>
<li>6 male-male wires</li>
<li>A button</li>
<li>A 220 Ohm resistor</li>
</ul>
Following the instruction that you can find in the video, build the circuit displayed in the figure and connect it to the board. 

<table>
<tr>
<td width="50%">The following images show how you have to connect the button and the LED to the board to let the program work. You have to connect four wires. The first goes from one leg of the button through a resistor (here 220 Ohm) to ground. The second goes from the corresponding leg of the button to Vcc (3,3 V). The third connects the first leg of the button to pin 17 which reads the state of the button. When the button is open (unpressed) there is no connection between the two legs of the button, so the pin is connected to ground (through the resistor) and we read a LOW. When the button is closed (pressed), it makes a connection between its two legs, connecting the pin to Vcc, so that we read a HIGH.<br> The cathode of the LED is connected to pin 26, while the anode is linked to Vcc through a resistor (220 Ohm).
Notice that at the beginning the voltage of the LED pin is floating, so it's important to initialize it to Vcc.</td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/03_ButtonLED.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/03_ButtonLED.png"></a></td>
<td width="25%"><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/03_ButtonLEDCircuit.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/03_ButtonLEDCircuit.png"></td>
</tr>
</table>
<hr>
<h3>How the program works</h3>
The initialization part does what is needed to access the memory, and configures the pin functions (pin 17 is an INPUT, pin 26 as OUTPUT). For a deeper explanation go to 1.2. Then the program works as follows:
<ul><li>The level of pin 17 is constantly monitored in a loop.</li>
<li>When a rising edge on pin 17 is detected, PIN 26 is pulled down, and the LED switches on.</li>
<li>When a falling edge on pin 17 is detected, PIN 26 is pulled up, and the LED switches off.</li>
</ul>


The program consists of 5 source files, each of them implementing a different functionality. 
In this program we need to :
<ol>
<li><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/wiki/LabButtonLED#mapping">Map the GPIO memory to a main memory location so that we can access it</a> </li>
<li><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/wiki/LabButtonLED#configure">Configure the pin function to input </a></li>
<li><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/wiki/LabButtonLED#readState">Read the state of the button</a></li>
<li><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/wiki/LabButtonLED#setState">Set to high or low the state of pin 26</li>
</ol>

<h4 id="mapping">1 - Mapping the GPIO memory to a main memory location</h4>

As explained in the introduction, we first need to open the device file, which in case we're working with Raspbian (32bits) is <code>dev/gpiomem</code>. 
Calling the open function is straightforward: since it needs 2 parameters, we need to load them in the first two registers (r0,r1) as established by the Procedure Call Standard. Then we just branch and link to the function, which will return in register r0 the file descriptor.

<table>
<tr>
<th>32bit</th>
<!--<th>64bit</th>-->
</tr>
<tr>
<td><code>
<pre>
 ldr     r0, deviceAddr  @ address of /dev/gpiomem
 ldr     r1, openMode    @ flags for accessing device
 bl      open
</pre>
</code></td>
<!--<td>
<code>
<pre>
ldr     x0, deviceAddr  // address of /dev/mem	 
ldr     x1, openMode    // flags for accessing device
bl      open
</pre>
</code>
</td>-->
</tr>
</table>

The instructions following the reported ones, check whether the file was opened correctly or not (open returns a -1 if an error occurred) and eventually print an error message on the screen and exit the program.

<br><br>
Once the file is opened correctly, we can use the file descriptor returned by <code>open</code> to map the memory to a main memory location. As we have already seen in the intro, the <code>mmap</code> function requires 6 arguments, but the calling procedure for AARCH32 reserves only 4 register to pass parameters. This means that the function will look for the last two parameters at the top 2 positions of the stack. Therefore when working with the 32bit OS we will need to push these two parameters into the stack and pop them once the function is called:

<table>
<tr>
<th>32bit</th>
<!--<th>64bit</th>-->
</tr>
<tr>
<td><code><pre>
    mov     r4, r0          @ use r4 for file descriptor
    ldr	    r5, gpio	    @ address of the GPIO
    <b>push    {r4, r5}</b>
    mov     r0, #NO_PREF    @ let kernel pick memory
    mov     r1, #PAGE_SIZE  @ get 1 page of memory
    mov     r2, #PROT_RDWR  @ read/write this memory
    mov     r3, #MAP_SHARED @ share with other processes
    bl      mmap
    <b>pop     {r4, r5}</b>
    cmp     r0, -1          @ check for error
    bne     mmapOK          @ no error, continue
    ldr     r0, memErrAddr  @ error, tell user
    bl      printf
    b       closeDev        @ and close /dev/gpiomem
</pre></code></td>
<!--<td><code><pre>
    mov     x19, x0         // use x19 for file descriptor
    mov     x0, #NO_PREF    // let kernel pick memory
    mov     x1, #PAGE_SIZE  // get 1 page of memory	
    mov     x2, #PROT_RDWR  // read/write this memory
    mov     x3, #MAP_SHARED // share with other processes	
    <b>mov     x4, x19	    // <b>/dev/mem</b> file descriptor</b>
    <b>ldr     x5, gpio        // address of GPIO</b>
    bl      mmap	
    cmp     x0, -1          // check for error
    bne     mmapOK          // no error, continue
    ldr     x0, memErrAddr  // error, tell user
    bl      printf
    b       closeDev        // and close /dev/mem
</pre></code></td>-->
</tr>
</table>

<h4 id="configure">2 - Configure the pin function</h4>
Now that we can access the GPIO registers, we need to configure the function of the pin, hence we need to modify the GPFSEL registers, which can be found at the beginning of the GPIO memory.
<br>
The part of the program that is in charge of configuring the pin functions is implemented in the assembly file gpioPinFSelect32.s. This file basically consist of a single routine, which takes as input the address of the GPIO in mapped memory, the pin number and the desired function, and updates the right register accordingly. This routine will be called outside this file, hence it is made global through the global directive.
<br> Each GPFsel register configures up to 10 pins, and reserver 3 bits for each pin (hence bit 30-31 are not used). As reported in the BCM2835 documentation at page 92, the function codes are:
<ul>
<li>000 = input</li>
<li>001 = output</li>
<li>100 = alternate function 0</li>
<li>101 = alternate function 1</li>
<li>110 = alternate function 2</li>
<li>111 = alternate function 3</li>
<li>011 = alternate function 4</li>
<li>010 = alternate function 5</li>
</ul>
For the aim of this laboratory we need to configure pin 17 as an input, therefore the third parameter passed to the function is 0. For pin 26, that is an output one, we pass 0.

<br>The first thing to do now, is to find out the address of the register we're going to modify, which will be the sum a base and an offset. The base is the address of the GPIO in mapped memory and the offset is calculated as follows:
<br><code>offset = (pinNumber/pins_per_regs)*4 (bytes for each register)</code> <br>
(which in our case is (17/10)\*4 = 1\*4=4, you can see in the <a href="#pin17fsel">image</a> that this is the correct offset that we need to access GPFSEL1). At this point, we can load the register of interest, in order to modify its value and store it back. 

<br>Next we have to find out which bits we have to modify, the "internal offset" in the register. To do so we calculate the remainder of the previous division 
<br><code>remainder = pinNumber - pinNumber\*offset</code><br>
 and multiply it by 3, because each pin is configured by 3 bits (in our case remainder = 17-1*10=7 hence the internal offset will be 21, as you can see from the figure below). The internal offset indicates the number of shifts that we have to perform to place the function number in the right position.

<br>The following images will make it all clearer:
<a id="pin17fsel" href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/pin17FSEL.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/pin17FSEL.png"></a>
At this point we can clear the 3 bits of intereset (<code>bic</code>) and then insert the new function with an <code>orr</code> instruction. Once we've done this, we're ready to store the value back into the memory.
Here's the code to perform these operations:
<table>
<tr>
<th>32bits</th>
<!--<th>64bits</th>-->
</tr>
<tr>
<td><code><pre>
@Compute address of GPFSEL register and pin field        
  mov   r3, #10         @ divisor
  udiv  r0, r5, r3      @ GPFSEL number

  mul   r1, r0, r3      @ compute remainder
  sub   r1, r5, r1      @     for GPFSEL pin  
        
@ Set up the GPIO pin function register in programming memory
  lsl   r0, r0, #W_SHIFT@ 4 bytes in a register, r0 = offset	 
  add   r0, r4, r0      @ GPFSELn address, r0 = base + offset
  ldr   r2, [r0]        @ get entire register
        
  mov   r3, r1          @ need to multiply pin
  add   r1, r1, r3, lsl 1 @    position by 3
  mov   r3, PIN_FIELD   @ gpio pin field (0b111)
  lsl   r3, r3, r1      @ shift to pin position
  bic   r2, r2, r3      @ clears the 3 bits related
                        @   to the pin of interest

  lsl   r6, r6, r1      @ shift function code to pin position	 
  orr   r2, r2, r6      @ enter function code		
  str   r2, [r0]        @ update register
</pre></code></td>
<!--<td><code><pre>
// Compute address of GPFSEL register and pin field        
  mov   w18, #PINS_IN_REG  // divisor
  udiv  w15, w20, w18      // GPFSEL number
      
  mul   w16, w15, w18      // compute remainder
  sub   w16, w20, w16      //     for GPFSEL pin	  

// Set up the GPIO pin function register in programming memory
  lsl   w15, w15, #W_SHIFT// 4 bytes in a register , x15=offset 
  add   x15, x19, x15     // GPFSELn address , x15=base+offset
  <a href="#loadSingle"><b>ldrsw x17, [x15]	  // get entire 32 bit register</b></a>
        
  mov   w18, w16          // need to multiply pin
  add   w16, w16, w18, lsl #1//    position by 3
  mov   w18, PIN_FIELD   // gpio pin field (0b111)

  lsl   w18, w18, w16    // shift to pin position
  bic   w17, w17, w18    // clears the 3 bits related to the pin of interest 

  lsl   w21, w21, w16    // shift function code to pin position
  orr   w17, w17, w21    // enter function code
  str   w17, [x15]	 // update register
</pre></code></td>-->
</tr>
</table>
<br>

<h4 id="readState"> 3 - Read the state of a pin </h4>
The implementation of the read function is made in gpioPinRead.s files (<a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/LabButtonCounter/32bit/gpioPinRead32.s">32bit</a>, <a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/LabButtonCounter/64bit/gpioPinRead64.s">64bit</a>).
This function needs as input the address of the GPIO in mapped memory and the number of the pin of which you want to read the state.<br>
First of all, you have to find the address of GPLEV0-GPLEV1 registers, the registers in which the states of the pins are saved (see <a href="https://github.com/elisa2995/RaspberryGPIO_LAB/wiki/GPIO#pinSetting">GPIO introduction</a>). To do so you simply have to add the offset of GPLEV (you can find it in Broadcom documentation) to the GPIO address in mapped memory.

<table>
<tr>
<th>32 bit</th>
<!--<th>64 bit</th>-->
</tr>
<tr>
<td><code> add     r4, r0, GPLEV0    @ pointer to GPLEV regs.</code></td>
<!--<td><code> add     x19, x0, GPLEV0  // pointer to GPSET regs.</code></td>-->
</tr>
</table>

Then you have to find in which GPLEV registers (GPLEV0 or GPLEV1) there is the field of the pin of interest and the position of this field.
The number of the GPLEV register can be found dividing the number of the pin by 32 (in every register there are 32 bit, each one dedicated to a single pin). The relative pin position within the register is given by the remainder of this division. 
<table>
<tr>
<th>32 bit</th>
<!--<th>64 bit</th>-->
</tr>
<tr>
<td><pre><code> 
lsr r0, r5, #DIV_32 @ pinNumber/32 = GPLEV number
lsl r1, r0, #DIV_32 @ r1 = GPLEV number * 32 to 
                    @ compute the remainder
sub r1, r5, r1      @ for relative pin position
lsl r0, r0, #W_SHIFT@ 4 bytes in a register, 
                    @ r0 = offset
add r0, r0, r4      @ address of GPLEVn, 
                    @ r0 = base + offset</code></pre></td>

<!--<td><pre><code> 
lsr w15, w20, #DIV_32 // pinNumber/32 = GPLEV number
lsl w16, w15, #DIV_32 // w16= GPLEV number * 32  
                      // to compute the remainder
sub w16, w20, w16     // for relative pin position        
lsl w15, w15, #W_SHIFT// 4 bytes in a register, 
                      // w15=offset			
add x15, x15, x19     // address of GPSETn, 
                      // w15=base+offset
</code></pre></td>-->
</tr>
</table>

The only thing left to do is reading the state of the pin of interest. To do so we load the entire register of which we want to retrieve a single bit (suppose it is bit N), and for this purpose, we perform N shifts right on the register: in this way we put the bit of interest in the less significant bit of the word.
<a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/PinRead01.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/PinRead01.png"></a>
At this point, we need to clear all the other bits in the registers: therefore we perform AND operation with the mask 0x1. In this way, we obtain the value we are looking for.
<a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/PinRead02.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/PinRead02.png"></a>

<table>
<tr>
<th>32 bit</th>
<!--<th>64 bit</th>-->
</tr>
<tr>
<td><pre><code> 
ldr r2, [r0]    @ get entire register
lsr r2, r2, r1	@ move the pin of interest in 
                @ the lowest bit of the register
and r2, r2, #0x1@ keep only the bit of interest		
mov r0, r2      @ return if the pin is high/low
</code></pre>

<!--<td><pre><code> 
ldrsw x17, [x15]  // get entire 32 bit register
lsr x17, w17, w16 // move the pin of interest in 
                  // the lowest bit of the register
and w17, w17, #0x1// keep only the bit of interest
mov w0, w17       // return if the pin is high/low
</code></pre></td>-->
</tr>
</table>

The function gpioPinRead is called from the main function. There are two loops:
<ul>
<li>an outer loop (countLoop) that each time the button is pushed prints on screen the value od the counter and decrements it</li>
<li>an inner loop (readAgain) that keeps reading the state of the button and ends only when a rising edge is detected</li>
</ul>

<table>
<tr>
<th>32 bit</th>
<!--<th>64 bit</th>-->
</tr>
<tr>
<td><pre><code> 
readAgain:
&#09;@ldr r0, =1	@ UNCOMMENT TO SEE THE EFFECT OF THE BOUNCING
&#09;@bl usleep
	
&#09;mov r7, r8	@ save old level of the pin in r7

&#09;mov r0, r5	@ GPIO programming memory
&#09;mov r1, PIN_BTN	@ pin to read
&#09;bl gpioPinRead	

@ If a rising edge is detected, the counter is decremented
@ Rising edge(transition from 0 to 1): _|¯
&#09;mov r8, r0      @ r8=new level of the pin
&#09;cmp r8, #1	@ r8=1 if the button has been pressed		
&#09;cmpeq r7, #0				
&#09;bne readAgain	@ if not rising edge
</code></pre>
<!--<td><pre><code> 
readAgain:
ldr x0, =1	  // MODIFY THIS VALUE TO SEE THE EFFECT THE BOUNCE
bl usleep
mov x22, x23	 // save old level of the pin in x22
mov x0, x20	 // programming memory
mov x1, #PIN_BTN // pin to read
bl gpioPinRead
//If we detect a rising edge, we decrement the counter
// Rising edge(transition from 0 to 1): _|¯
mov x23, x0	// x23=new level of the pin
cmp x23, #1	// x23=1 if the button has been pressed	
bne readAgain
cmp x22, #0				
bne readAgain	// if not rising edge
</code></pre></td>-->
</tr>
</table>
<h4 id="setState">4 - Set the state of a pin</h4>
To set the state of a pin you either have to:
<ul>
<li>Write a 1 in the proper bit of GPSETx register -> pin level becomes HIGH</li>
<li>Write a 1 in the proper bit of GPCLEARx register -> pin level becomes LOW</li>
</ul>
This is similar to reading the value of the pin as explained in the previous paragraph, but instead of just loading and shifting the register, you also need to store it back with the value of the pin of interested modified. If you write a 0 to any of the two register, this will have no effect.
The functionalities to modify the value of GPSET registers are implemented in gpioPinSet32.s, while the one to modify GPCLEAR registers are implemented in gpioPinClear32.s. The two codes are basically the same, the only thing that changes is the value of the offset of the two set of registers.
<table>
<tr>
<th> 32 bit </th>
<!--<th> 64 bit </th>-->
</tr>
<tr>
<td><pre><code> 
@ Compute address of GPSET register and pin field   
lsr	r0, r5, #DIV_32		@ pinNumber/32 = GPSET number
lsl	r1, r0, #DIV_32		@ r1 = GPSET number * 32 to compute the 
sub     r1, r5, r1      	@ 	for relative pin 
lsl     r0, r0, #W_SHIFT	@ 4 bytes in a 
r0 = add     r0, r0, r4      	@ address of GPSETn	          
                                @ r0 = base + offset
              
@ Set up the GPIO pin function register in programming memory
ldr     r2, [r0]        	@ get entire register
mov     r3, PIN         	@ one pin
lsl     r3, r3, r1      	@ shift to pin position
orr     r2, r2, r3      	@ set bit
str     r2, [r0]        	@ update register
</code></pre></td>
<!--<td><pre><code>
// Compute address of GPSET register and pin field  
lsr	w15, w20, #DIV_32		// pinNumber/32 = GPSET number
lsl	w16, w15, #DIV_32		// w16= GPSET number * 32  to compute the remainder
sub     w16, w20, w16      		//     for relative pin position
lsl     w15, w15, #W_SHIFT		// 8 bytes in a register, w15=offset
add     x15, x15, x19      		// address of GPSETn, w15= base+offset

ldrsw	x17, [x15]			// get entire 32 bit register

mov     w18, PIN         		// one pin
lsl     w18, w18, w16   		// shift to pin position
orr     w17, w17, w18  		 	// clear bit
str	w17, [x15]			// update register

</code></pre></td>-->
</tr>

</table>
<hr>
<h3>Button Bouncing</h3>
If you try to press the button on the side, you will see that sometimes the value of the counter decrements 2 times instead of 1. The reason of this behavior is button bouncing: when you press the button, it can happen that the mechanical part vibrates and that the contact is not immediately stable. To better observe this phenomenon you can use the oscilloscope as illustrated in the video.
To deal with this problem it is possible to add a delay after the rising edge is detected, you can do so by uncommenting lines which make the process sleep between one read and the other.
<center>
<a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/oscilloscope.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/oscilloscope.png"></img></a>
</center>
<hr>
<h4>Implementing the program at 64 bit</h4>
Now you can implement this same program at 64 bits. The implementation is straightforward, but take care of this issues:
<ul>
<li>Aarch64 has 31 register in user mode, which name is x0-x30. To access only the lower part of these register you can use w0-w30.</li>
<li>Aarch64 reserves registers x0-x7 to pass parameters, while in Aarch32 we could only use r0-r3 and any further parameter was passed through the stack. (Useful in calling mmap).</li>
<li>Access to GPIO register is assumed to be on 32 bit. Trying to access with a load a register which address ends with -04 may cause a segmentation fault (misaligned memory access), therefore consider using ldrsw, which loads a single 32 bit word.</li>
<li>In 64 bit ISA there are not push and pop instructions, so to do these operations you have to directly store and load the values into the stack. You can take advantage of the instructions stp and ldp that allow you, respectively, to store and load 2 registers at a time (in this way it's easier to maintain the alignment of the stack, that has to be 16 bytes)</li>
<li>In 64 bit ISA there is an instruction (ret) that directly branches to the address contained in lr. Use this instead of bx lr.</li>
<li>In 64 bit isa the predicators can only be added to the branch instruction b while in 32 bit ISA it's possible to use them with generic instructions</li>
<li>Gentoo provides the device dev/mem (instead of dev/gpiomem), through which is possible to access the whole memory, therefore the program has to be run as super user, since accessing the whole memory could be dangerous.</li>
</ul>
