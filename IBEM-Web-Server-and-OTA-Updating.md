The IBEM Firmware includes the ElegantOTA firmware updating integration.  This allows over the network, remote re-flashing of the IBEM board.

* _Remember, each device on the network will have a unique IP address, so it is good to keep a record of these for the future._

Once you have the boards IP address, as shown in the OLED or Serial Monitor, go to a web browser on your network and enter the IP address.

![Display IBEM Web Page](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Web%20Server.png)

* Click on, _'Click Here'_ to open the OTA Page

![IBEM OTA Firmware Updating Page](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Web%20Server%20OTA.png)

* Click _'Choose File'_, then select the firmware .bin file using the file explorer and click _'Open'_.  ElegantOTA will then automatically upload, reflash and reboot the IBEM board.