## Preparing & uploading the sketch
1. Make sure that the data folder is located in the same directory as the Moodlite.ino
2. Open the Moodlite.ino in Arduino IDE
3. To make sure, everything (libraries, board etc.) is setup right, you may click the verify button at first (or press `CTRL+R`)
4. You may see following warnings. This is nothing to worry about and totally normal
![](https://i.imgur.com/10NOaXe.png)
5. Now have a look at the code and search for a section that is marked with `Basic Settings`. Configure everything the way you need it. For your first start with Moodlite just set STATIC_IP to `false` and leave everything else as it is
6. Before uploading check if the right COM port is selected in the _Tools_ menu -> _Port_ (after you connected the NodeMCU to your machine, of course)
7. Then click the _Upload_ button (or press `CTRL+U`)
8. When this worked without errors you now have to upload the web server files by using those menu items

![](https://raw.githubusercontent.com/spigotx/Moodlite/master/_files/SPIFFS.png)