## MicroGUI Core
MicroGUI-Embedded is currently built on the [Arduino ESP32 Core](https://github.com/espressif/arduino-esp32).This is due to the displays used for development of the MicroGUI MVP (minimum viable product). The code for the MicroGUI Core is found [here](https://github.com/microgui/MicroGUI-Embedded/blob/main/src/MicroGUI.cpp)

### Core Dependencies
The MicroGUI Core library is built with a few library dependencies to achieve its functionality.

For rendering graphics, MicroGUI-Embedded makes use of [LVGL](https://github.com/lvgl/lvgl) by LVGL.

For display drivers, MicroGUI-Embedded currently makes use of [LovyanGFX](https://github.com/lovyan03/LovyanGFX) by lovyan03. This library is solely used because it works with the WT32-SC01 display, however there are many more libraries that may be used for display drivers. Depending on interest in and future development of this project, switching to another display driver library or digging deeper into LovyanGFX might be beneficial to support more different displays.

For parsing JSON from the MicroGUI web application, this library makes use of [ArduinoJson](https://github.com/bblanchon/ArduinoJson) by bblanchon.

For managing objects created when rendering a GUI with this library, [LinkedList](https://github.com/ivanseidel/LinkedList) by ivanseidel.


### Core Structure


## MicroGUI Remote
MicroGUI Remote is the extension that enables displays to be connected to WiFi networks and later monitored and controlled remotely. The code for MicroGUI Remote is found [here](https://github.com/microgui/MicroGUI-Embedded/blob/main/src/RemoteMicroGUI.cpp)

### Remote Dependencies
The [Arduino ESP32 Core](https://github.com/espressif/arduino-esp32) already includes many [libraries](https://github.com/espressif/arduino-esp32/tree/master/libraries) for Arduino compatibility.

Beyond these, [ESPAsyncWebserver](https://github.com/me-no-dev/ESPAsyncWebServer) is utilized by MicroGUI-Embedded to handle WiFi traffic asynchronously.

### Remote Structure