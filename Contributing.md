# IDE

FENIX RX5808 Pro Diversity uses the [rogerclarkmelbourne/Arduino_STM32](https://github.com/rogerclarkmelbourne/Arduino_STM32) library with the Arduino IDE.  Follow the [installation wiki](https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Installation) to setup.

Settings under the Tools menu should look like below. **Note the 48MHz CPU speed**.  This is required for the correct menu resolution output to the goggles.

* Board: "Generic STM32F103C series"
* Variant: "STM32F103CB (20k RAM, 128k Flash)"
* CPU Speed(MHz): "48MHz (Slow -with USB)"
* Upload method: "Serial"

Depending on your hardware you can upload and run the Blink example to confirm the IDE and upload is working.  The LED pin can be changed to any LED pin defined in [settings.h](https://github.com/JyeSmith/FENIX-rx5808-pro-diversity/blob/master/src/rx5808-pro-diversity/settings.h).  

# Libraries

4 key libraries are required.

* [Adafruit_SSD1306_STM32](https://github.com/rogerclarkmelbourne/Arduino_STM32/tree/master/STM32F1/libraries/Adafruit_SSD1306) - This has been modified and is in the src folder.
* [Tamakichi/ArduinoSTM32_TNTSC](https://github.com/Tamakichi/ArduinoSTM32_TNTSC) - This has been modified and is in the src folder.
* [Tamakichi/ArduinoSTM32_TVout](https://github.com/Tamakichi/ArduinoSTM32_TVout) - This has been modified and is in the src folder.
* [PaoloP74/extEEPROM](https://github.com/PaoloP74/extEEPROM) - Can be downloaded from [PaoloP74/extEEPROM](https://github.com/PaoloP74/extEEPROM) or found in src/libraries.
