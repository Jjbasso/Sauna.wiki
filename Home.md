Welcome to the Sauna wiki!


Din Rail links for esp 32
https://www.hwhardsoft.de/english/projects/arduibox-nodemcu/

MDI Icon Link: 
https://pictogrammers.github.io/@mdi/font/6.7.96/

Good Starting point for platform.io.  No time better then now to expand y our platform skills
https://dronebotworkshop.com/platformio/

emc2101 pin out description

**Power Pins**
* **VIN** - this is the power pin. Since the sensor chip uses 3 VDC, we have included a voltage regulator on board that will take 3-5VDC and safely convert it down. To power the board, give it the same power as the logic level of your microcontroller - e.g. for a 5V microcontroller like Arduino, use 5V
* **3Vo** - this is the 3.3V output from the voltage regulator, you can grab up to 100mA from this if you like

* **GND** - common ground for power and logic

**I2C Logic Pins**
* **SCL** - I2C clock pin, connect to your microcontroller I2C clock line. This pin is level shifted so you can use 3-5V logic, and there's a 10K pullup on this pin.
* **SDA** - I2C data pin, connect to your microcontroller I2C data line. This pin is level shifted so you can use 3-5V logic, and there's a 10K pullup on this pin.


**Other Pins**
* **TACH** -Tachometer input for 4-pin fans or alert/interrupt pin
* **ALERT** - This is the same pin as TACH, it can also be used for interrupts
* **FAN** -The fan control output pin for 3 or 4 pin fans. Defaults to PWM output but can be configured to use a DAC to output a DC voltage
* **DN** - External temperature diode negative pin
* **DP** - External temperature diode positive pin

Designing the CT circuit
*Find peak current of coil  we are looking to reach 100 RMS Amps
Primary peak-current = RMS current × √2 = 100 A × 1.414 = 141.4A

*Find secondary coil peak current
Secondary peak-current = Primary peak-current / no. of turns = 141.4 A / 2000 = 0.0707A

*The voltage across the burden resistor at peak-current should be equal to one-half of the Arduino analog reference voltage. (AREF / 2)
If you're using an esp32 running at 3.3V: AREF / 2 will be 1.65 Volts. 

*Ideal burden resistance = (AREF/2) / Secondary peak-current = 1.65 V / 0.0707 A = 23.34 Ω
Always choose the smaller value, or the maximum load current will create a voltage higher than AREF.

Formula rolled up
Burden Resistor (ohms) = (AREF * CT TURNS) / (2√2 * max primary current)






