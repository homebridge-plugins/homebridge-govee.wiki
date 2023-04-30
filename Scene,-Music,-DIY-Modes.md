## v9 Beta Version

⚠️ The upcoming v9 of the plugin changes how scene codes are found and configured. This is to:

- make finding scene codes straightforward and reliable
- allow scene codes to be sent via LAN mode
- bring some consistency to how the plugin handles scenes

Instructions coming soon

## v8 Current Version

If your Govee light supports AWS or BLE control, it is possible to set up HomeKit scenes to use different scenes and modes that you have set up in the Govee app. This includes scenes, music mode and DIY modes that you have created.

⚠️ This does not currently work for all models.

### Requirements

* A model that supports AWS or BLE control (for BLE control you will need to enable this in the plugin configuration)
* The Eve app on your iPhone to create the scenes that will then appear in the Home app

### Step 1: Finding The Code

You will need to find a specific code that you can enter into the configuration for each scene that you want to create. The code is the same for AWS and BLE control, however, finding the code is much easier if the model supports AWS (wifi).

All codes are 40 characters in length and start with `33`, for example:

```
3305042000000000000000000000000000000012
```

Codes that you may see in the logs beginning with `aa` are not valid.

#### Finding an AWS code

* Ensure your phone's Bluetooth is **disabled** - to ensure the Govee device is connected to wifi
* If the device is already in the scene/mode you wish to use, then turn the light into a different scene/mode
* Switch to the mode/scene you wish to use
* Look in the Homebridge/HOOBS log, you should see an entry appear like this:
    ```
    [Govee] [Device Name] current scene [3305042000000000000000000000000000000012].
    ```
* This code may not appear straight away - try force closing the Govee app, then reopening and going to the device page again
* Copy/save the code somewhere handy

#### Finding a BLE code

Finding a BLE code is more challenging as the plugin cannot find this for you.

* Some codes have been documented at [Govee-Reverse-Engineering](https://github.com/egold555/Govee-Reverse-Engineering) for different models

I am unable to help find scenes or modes that aren't on this list. You can experiment with these codes or find an exact code yourself with some reverse engineering/sniffing.

⚠️ Note that scene codes for a specific mode may vary between different models.

### Step 2: Configure The Code

You can use the plugin settings within Homebridge/HOOBS UI to enter the code found above. Within the 'Light Devices' section you should set up an entry for your device and then configure your code as shown:

![Example settings screen](https://user-images.githubusercontent.com/43026681/205326763-c456012b-9e64-4c8f-a5e0-f2b6f67bd26f.png)

The plugin offers the option for ten different codes with a naming scheme for two music modes, four scenes four DIY modes and four segmented light modes. This is just a naming scheme for ease - any code can go in any section.

Save your config and restart the plugin.

### Step 3: The Eve App

When the plugin restarts, it will add buttons for each of the codes that you have entered in the configuration. These buttons are **only** visible in the Eve app and can be seen when clicking on the corresponding accessory.

The plugin will also add an extra button called 'Colour Mode' that can be used to revert the device back to colour mode.

![Eve App](https://user-images.githubusercontent.com/43026681/129170922-466a296b-b098-4cfc-9164-3ef45f48242e.jpg)

These buttons are **stateless** which means they do not reflect the current state of the device. Turning one of the buttons ON will simply send a command to the device to switch to this mode. After three seconds, the button will revert back to OFF (although this only seems apparent when refreshing the accessory page).

### Step 4: Creating HomeKit scenes

You can create scenes within the Eve app so you can access these Govee modes from within the Home app itself. From the Eve app:

* Click the 'Automation' tab at the bottom of the app and make sure you are then on the 'Scenes' tab at the top
* Click on 'Add Scene'
* Click on 'Add Actions', choose the accessory, and click on the button for the scene and make sure the value is 'ON'
* Click on 'Add' at the top of the screen
* Click on 'Next' at the top of the screen
* Enter a name for the scene (and an icon!) and click on 'Done' at the top of the screen
* The scene should now be created and if you open the Home app the scene should be visible in the room where the device is located