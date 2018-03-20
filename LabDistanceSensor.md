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