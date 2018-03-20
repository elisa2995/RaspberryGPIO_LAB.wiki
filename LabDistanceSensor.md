The aim of this program is to use an ultrasonic distance sensor to detect objects and print to screen their distance. The source code can be found <a href="https://github.com/elisa2995/RaspberryGPIO_LAB/tree/master/LabDistanceSensor">here</a>.
<h3>Setup</h3>
<table>
<tr>
<td width="50%">The following images show how you have to connect the sensor and the board to let the program work. The sensor we used is the Ultrasonic Ranging Module HC-SR04, you can find <a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/Sensor_HCSR04.pdf">here</a> some documentation.<br>
The sensor has 4 legs. Starting from left to right you have to connect them to GND, pin 11 (ECHO), pin 26(TRIGGER) and Vcc respectively.<br>
The sensor works as follow: when the TRIGGER pin is kept HIGH for at leat 10 us the sensor pulls up the ECHO pin and starts sending ultrasonic waves. When it receives back the first echo it pulls down the ECHO pin.
</td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/04_Distance.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/04_Distance.png"></a></td>
<td width="15%"><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/04_DistanceCircuit.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/04_DistanceCircuit.png"></td>
</tr>
</table>

<h3>How the program works</h3>
The program does the following operations:
<ol>
<li>Map the GPIO memory to a main memory location so that we can access it (see "Mapping the GPIO memory to a main memory location" of previous exercises)</li>
<li>Configure the ECHO pin as input and the TRIGGER pin as output (see "Configure the pin function" explanation in previous exercises)</li>
<li>For 8 times:<ul>
<li>Pull up the TRIGGER pin for 10 us and then pull it down(see ???? explanation of previous exercise) </li>
<li>Keep reading the value of the ECHO pin (see "Read the state of a pin" explanation in previous exercises) until it is pulled up(the sensor starts sending ultrasonic waves) and save the time</li>
<li>Keep reading the value of the ECHO pin (see "Read the state of a pin" explanation in previous exercises) until it is pulled down(the first echo signal comes back) and save the time</li>
<li>Calculate the distance of the object from the elapsed time and print it on screen</li>
</ul></li>
</ol>

<h3>Dealing with the time</h3>
The program counts the round trip time of the echo, in order to retrieve the distance of the detected object. <br>
To do so it exploits the System Timer of the Raspberry Pi and we found some useful tips at <a href="https://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/os/ok04.html">Baking Pi – Operating Systems Development</a>.
<h4>System Timer</h4>
For counting the time, we had to map the registers of the System Timer in the main memory. To do so we had to access <code>/dev/mem</code>, hence to let this program work <b>it is mandatory</b> to run it as <code>root</code>.
The mapping process is the same discussed at "Mapping the GPIO memory to a main memory location". Since we had to do the mapping twice (once for the GPIO memory and once for the System Timer memory) we created a source file which
implements the whole mapping logic (<code><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/LabDistanceSensor/32bit/map32.s">map32.s</a></code>).
The functions that use the System Timer are implemented in <code><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/LabDistanceSensor/32bit/systemTimer32.s">SystemTimer32</a></code>.
These functions are:
<ul>
<li><code>getTimestamp</code><br> This function returns the current timestamp. This value is represented as a 64 bit number so to store the whole content in AArch32 we have to use two registers. Even if it could seem easier to get this value in AArch64, trying to load it with a single <code>ldr</code> would lead to a segmentation fault because the address is not a multiple of 8 bytes(to solve this problem it is necessary to load the higher and lower part separately and then combine them in a single 64 register). 
<table>
<tr>
<td>32 bit</td>
<!--<td>64 bit</td>-->
</tr>
<tr>
<td><pre><code>
ldr  r0, progMemAddr	       @ pointer to the address 
                               @ of TIMER regs
ldr  r0, [r0]		       @ address of TIMER regs
ldrd r0, r1, [r0, #CLO_OFFSET]
</code></pre></td>
<!--<td><pre><code>
ldr  x0, progMemAddr         // pointer to the address 
                             // of TIMER regs
ldr  x0, [x0]                // address of TIMER regs
ldrsw  x1, [x0, #CLO_OFFSET] // lower 32 bits of the 
                             // system timer
ldrsw  x2, [x0, #CHI_OFFSET] // higher 32 bits of the
                             // system timer
lsl  x2, x2, #32				
orr x0, x1, x2               // combine the two parts 
                             // in a single dword
</code></pre></td>-->
</tr>
</table>
</li>
<li><code>getElapsedTime</code> <br>
This function receives in input two timestamps and it computes the difference between them. Each timestamp is represented by two different registers so, to do the operation correctly, you have to subtract first the two lower parts and then the higher parts. This last subtraction has to take into account the possible borrow generated by the first operation, so you have to use <code>sbc</code> instruction.
<table>
<tr>
<td>32 bit</td>
<!--<td>64 bit</td>-->
</tr>
<tr>
<td><pre><code>
subs  r0, r2, r0  @ subtract the lower part of the two timestamps
sbc  r1, r3, r1	  @ subtract the higher part of the two timestamps, 
                  @ eventually subtracting the borrow generated by
                  @ the previous sub
</code></pre></td>
<!--<td><pre><code>
sub 	x0, x1, x0
</code></pre></td>-->
</tr>
</table>
</li>

<h4>Where is the object?</h4>
The Ultrasonic Sensor sends out a high-frequency sound pulse. As the wave hits an object it is reflected back. 
The speed of sound is 340 meters per second in air, so we can determine the distance of the detected object with this simple calculation:<br><br>

distance [cm]= (sound_speed[cm/μs] * elapsed_time[μs])/2 = 
<br>= (340 *10^-4 [cm/μs]) * (elapsed_time[μs]) /2 =
<br>= 170 * 10^-4 *elapsed_time [cm] ≃ elapsed_time/58 [cm]

You have to divide by 2 because the sound wave has to travel to the object and back.
The time that we have to use is the elapsed time between when an ultrasonic wave is transmitted and when it is received.
To have a more reliable result, the program takes the measure 8 times and then it does the average. Measures (in term of elapsed time) are saved into a file called measures.txt. 
<hr>
<h3 id="poll">CPU stress and polling performance</h3>
To see how polling performance is affected by different CPU workloads, we exploited:
<ul>
<li>stress tool (<code>sudo apt-get install stress</code> on Raspbian or <code>sudo emerge stress</code> on Gentoo).</li>
<li><a href="https://github.com/opsengine/cpulimit#install-instructions">CPU usage limiter</a></li> 
<li><a href="http://man7.org/linux/man-pages/man1/top.1.html"><code>top</code></a> command, to display Linux processes</li>
<li>A program able to generate heavy workload (you can use one of the previous program exercise commenting the delay in the loop that does the polling)</li>
</ul>
We decided to stress progressively the 4 CPUs (percentages are reported as based on a single CPU - e.g. 200% means that 2 CPUs are fully stressed).<br>
For example to stress the CPUs at 320% we run:<br><br>
<table>
<tr>
<td>
<pre>
<code>
sudo stress --cpu 3
</code>
</pre>
<br>
in parallel with:<br>
<pre>
<code>
sudo cpulimit -l 20 programxx
</code>
</pre>
</td>
<td>
<a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/Stress320.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/Stress320.png"></a>
</td>
</tr>
</table>
<h4>Performance analysis</h4>
We took 24 measures for each different workload, with objects at 17cm and 189cm. We obtained these results:<br><br>
<table>
<thead>
<tr>
<th>Arch</th>
<th>17 cm</th>
<th>189 cm</th>
</tr>
</thead>
<tbody>
<tr>
<td>32 bit</td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b32.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b32.png"></a></td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b32.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b32.png"></a></td>
</tr>
<tr>
<td>64 bit</td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b64.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b64.png"></a></td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b64.png"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b64.png"></a></td>
</tr>
</tbody>
</table>
<br>
We aggregated the measures into boxplots: <br><br>
<table>
<thead>
<tr>
<th>Arch</th>
<th>17 cm</th>
<th>189 cm</th>
</tr>
</thead>
<tbody>
<tr>
<td>32 bit</td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b32.jpg"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b32.jpg"></a></td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b32.jpg"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b32.jpg"></a></td>
</tr>
<tr>
<td>64 bit</td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b64.jpg"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m17b64.jpg"></a></td>
<td><a href="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b64.jpg"><img src="https://github.com/elisa2995/RaspberryGPIO_LAB/blob/master/media/m189b64.jpg"></a></td>
</tr>
</tbody>
</table>
<br>
From the charts we can see that:
<ul>
<li>The performance is not affected as long as 1 CPU is free</li>
<li>When the object is closer (17 cm), the measure is quite stable</li>
<li>At 189 cm, the measure progressively worsens with the workload: the number of outliers grows up to 5/24 when the stress is maximum</li>
</ul>