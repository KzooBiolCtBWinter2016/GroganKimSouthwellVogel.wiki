Firstly, we used the Arduino software so there would be a mode of communication between the code we wrote and the system we created. When beginning to write the pseudocode, aspects of code from two sources were adapted and tweaked to fit our initial fritzing diagram (Newsome, Whiddon , & Burton, 2016)(Banzi & Shiloh, 2016). Once in the lab however, the fritzing diagram was adjusted to fit the code.


In order to create the system for our board, we used a 10k resistor and three pins. There is a great deal of variation that could take place when connecting the board to the Arduino and heating element, but ours was correlated to the pins in described in our code. The most notable arrangement of our pins however, was the need to establish a ground from our heating element, as well as a ground directly from the breadboard. 


During the testing phase of our code we exchanged the heating device with a standard desk lamp with the same voltage output requirements as the heating element to prevent any possible damage from the excessive heat needed to heat the large aquarium. By placing the thermometer that read into the Arduino into a smaller body of water (1 cup) at room temperature, we were able to quickly fluctuate the temperature read into the serial output window of our code. If the temperature dropped below our threshold of tolerance(24o C) our code would complete the circuit and turn the lamp on.


After confirming the code was sufficient, we increased the scale of our experiment, filling our aquarium with the recommended amount of water. Since we found the heating of the water was not homogenous (it was substantially warmer closer to the heating element) we found it necessary to add a device that would stir the water indefinitely. To confirm our findings we used an independent thermometer by Vernier to measure temperature. The temperature read from the Vernier LabQuest was read into and plotted by Logger Lite by Vernier. When the temperature output from the thermometer to the Arduino was too low, we used a heating device connected to a powerswitch tail to turn on and heat up the water in the aquarium. The temperature was then outputted to the Arduino’s serial output window. 



Banzi, M., & Shiloh, M. (n.d.). Getting started with Arduino. Sepastopol, CA: Maker Media. 


Newsome, T., Whiddon, J., & Burton, M. (2016, January 15). Dallas Temperature Control Library. Retrieved March 09, 2016, from 
http://www.milesburton.com/?title=Dallas_Temperature_Control_Library 
