## Download
Download the newest version of Arduino IDE from [here](https://www.arduino.cc/en/main/software) and install it.

## Adding the ESP8266 to your boards
1. Go to _File_ -> _Preferences_ and add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` to the _Additional Boards Manager URLs_. You can add multiple URLs, separating them with commas.

![](https://i.imgur.com/f8FWSBn.png)

2. Go to _Tools_ -> _Board_ -> _Boards Manager..._

![](https://i.imgur.com/qz8yuQm.png)

3. Type `ESP8266` into the search
4. Select **esp8266 by ESP8266 Community** and click _Install_

![](https://i.imgur.com/aAE1Gbo.png)

## Adding the required libraries
### General
You can add libraries by going to _Sketch_ -> _Include Library_ and then choose _Manage Libraries..._ or _Add .ZIP Library..._. This depends on the library you want to download.

![](https://i.imgur.com/Of5GMiL.png)

### ESPAsyncWebServer
Download the library [here](https://github.com/me-no-dev/ESPAsyncWebServer/archive/master.zip) and add it by using _Add .ZIP Library..._

### ESPAsyncTCP
Download the library [here](https://github.com/me-no-dev/ESPAsyncTCP/archive/master.zip) and add it by using _Add .ZIP Library..._

### Timezone
Just use _Manage Libraries..._, search for `Timezone` and install it.

![](https://i.imgur.com/ZkAYL5F.png)

### Timer
Download the library [here](https://github.com/JChristensen/Timer/archive/master.zip) and add it by using _Add .ZIP Library..._

### Time
Download the library [here](https://github.com/PaulStoffregen/Time/archive/master.zip) and add it by using _Add .ZIP Library..._

### PubSubClient
Just use _Manage Libraries..._, search for `PubSubClient` and install it.

![](https://i.imgur.com/0A9UWWJ.png)

### FastLED
Just use _Manage Libraries..._, search for `FastLED` and install it.

![](https://i.imgur.com/flDvxxT.png)

## Adding SPIFFS support
In order to upload the webserver files you need to add the SPIFFS support.
1. Download the tool [here](https://github.com/esp8266/arduino-esp8266fs-plugin/releases/download/0.3.0/ESP8266FS-0.3.0.zip)
2. In your Arduino sketchbook directory, create tools directory if it doesn’t exist yet
3. Unpack the tool into tools directory (the path will look like `<home_dir>/Arduino/tools/ESP8266FS/tool/esp8266fs.jar`)
4. Restart Arduino IDE and check the _Tools_ menu for `ESP8266 Sketch Data Upload`

![](https://i.imgur.com/2FBxwDV.png)

## Loading the right settings
Open the _Tools_ menu and set everything like shown below

![](https://i.imgur.com/Dkq4JZP.png)