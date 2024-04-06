The IBEM board has dual parallel current sensors which are fed into separate ADS1115 channels, to provide an amalgamated current. 

A single DC Current Offset is provided in the firmware, to easily 'zero' the current, whilst maintaining linear current readings.

**The simple process to calibrate the current on your board is:**

1) Connect the board to the battery system.  
	* *Importantly disconnect/switch out, any chargers/inverters etc. so no load or charge.*
2) Take a current reading using the software serial monitor, OLED display or the web interface.
3) Enter the 'current' value into the DCCurrentOffset.  
	* _This can be found in the adc.h include file._
4) Reflash and calibration is complete.

**Read the Zero Current value (in our prototype example it shows -1.70A)**
![OLED Example](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Current%20Calibration%201%20-%20Base%20Reading%20from%20OLED.jpg)

![Web Page Example](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Current%20Calibration%201%20-%20Base%20Reading.png)

**Update the the DCCurrentOffset value (Example from 0.00A to -1.70A)**
![Default Value](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Current%20Calibration%201%20-%20Base%20Value.png)

![Updated Value](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Current%20Calibration%202%20-%20Updated%20Offset.png)

**After Flashing - Validate the the DCCurrentOffset value is correct**
![Validate Reading at Zero Current Flow](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Current%20Calibration%202%20-%20Post%20Offset.png)
