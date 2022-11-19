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

