# Welcome to the AvansSmartMeterP1Port wiki!
## Components needed:
-ESP-32 Devkit V1

-SD card module

-P1 port to DuPont connector ([I used this one](https://www.tinytronics.nl/shop/en/cables-and-connectors/cables-and-adapters/ethernet-and-telephone/rj12-to-6-pins-dupont-jumper-adapter))

-SDD1306 128x64 I2C OLED 

- 1kΩ resistor

- 10Ω resistor

### Make sure you have installed the ESP32 in the Arduino IDE board manager, [see here how to do it](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)

### Then also install the following libraries:
[U8g2lib](https://github.com/olikraus/u8g2) (Also available in Arduino IDE Library Manager)

[ESP32WebServer](https://github.com/Pedroalbuquerque/ESP32WebServer) 

[See how to install Github library in Arduino IDE](https://wiki.seeedstudio.com/How_to_install_Arduino_Library/#:~:text=Since%20you%20have%20downloaded%20the,the%20library%20is%20installed%20successfully.)

## The schematic:
![image](https://user-images.githubusercontent.com/57322350/206286635-1f368e45-3b3f-46b9-a8f1-eda5dc5cadbf.png)

# Uploading the code
Download the INO files and open them in the Arduino IDE, select 'ESP32 Dev Module' in the Tools->Boards settings

Now click upload

