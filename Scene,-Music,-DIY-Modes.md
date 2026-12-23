If your Govee light supports AWS, LAN or BLE control, it is possible to set up HomeKit scenes to use different scenes and modes that you have set up in the Govee app. This includes scenes, music mode and DIY modes that you have created.

⚠️ This does not currently work for all models.
### 

## Step 1: Finding The Code

Scene codes are found using a 'Tap to Run' command in the Govee app. This:

- makes finding scene codes straightforward and reliable
- allows scene codes to be sent via LAN mode
- allows scene codes to be sent via BLE mode (separate scene code required - see below)

> **Note**
> The steps in the Govee app are to create a 'Tap to Run' command for the scene you wish to integrate. Once you have found the scene code within the Homebridge log, you can delete the 'Tap to Run' command in the Govee app

> **Note**
> You must have your Govee username and password in the plugin configuration for this to work

Instructions:

- Make sure you have the latest version of the Govee app installed on your mobile
- Open the Govee app and navigate to the home icon in the bottom menu and then the 'Home' tab at the very top (next to 'Device' and 'Automation')
- In the 'Default' section, click on the + to add a new 'Tap to Run' command:

    <img src="https://user-images.githubusercontent.com/43026681/235347791-ac639ccb-1a51-4c77-bceb-b75890808671.jpeg" width="400">

- Give this action a name (for example here I have named it 'Sunrise Scene', then click on the + to add an action:

    <img src="https://user-images.githubusercontent.com/43026681/235347975-5550d361-03d8-4995-a3d9-00ea2c357d81.jpeg" width="400">

- On the next screen, select the device that you wish to find a scene code for
- Then select the function you wish to find the scene code for (in this case I will select Mode):

    <img src="https://user-images.githubusercontent.com/43026681/235348072-0e3e6f53-54f0-430f-8603-4b802ecff7d3.jpeg" width="400">

- For the purposes of finding a scene code for a specific mode, select just one mode from the list that you require and click 'Confirm':

    <img src="https://user-images.githubusercontent.com/43026681/235348168-2dd22b42-3567-46bf-92d9-e4430d5949eb.jpeg" width="400">

- When redirected back to the previous screen, now click the yellow tick/check icon in the top right-hand corner
- Again you'll be redirected back to the previous screen, now click the yellow tick/check icon in the top right-hand corner:

    <img src="https://user-images.githubusercontent.com/43026681/235348258-1406111d-bf7b-4c1d-bf36-f6c2f923d795.jpeg" width="400">

- This 'Tap to Run' action is now saved and you can exit the Govee app
- Restart the `homebridge-govee` plugin and watch the logs as it restarts - you should see an entry (or entries) with the accessory name and the 'Tap to Run' name from the earlier step:
    ```
    [Govee] [Desk Lamp] [Sunrise Scene] [AWS] owABCwcJAGQAAAAIDIsA/0hJSvg=,owFLTE1OT1BRUlMMABKJbG1ub34=,owJwcXJzdHV2dwz/GfRgYWJjZNs=,owNlZmdoaWprDN400lRVVldYWfE=,owRaW1xdXl8Y/wAAAAECAwQFBkY=,owUHCAkKCwwNDg8QERITFBUWF6E=,owYY/38AGBkaGxwdHh8gISIjJBk=,owclJicoKSorLC0uLxj//wAwMZk=,owgyMzQ1Njc4OTo7PD0+P0BBQuk=,owlDREVGRwwAAP94eXp7fH1+fxo=,o/+AgYKDAAAAAAAAAAAAAAAAAFw=,MwUELAEAAAAAAAAAAAAAAAAAAB8=
    [Govee] [Desk Lamp] [Sunrise Scene] [BLE] MwUELAEAAAAAAAAAAAAAAAAAAB8=
    ```
- Depending on what modes your model supports, you may only see one of these lines.
  - The `[AWS]` line is the scene code for the cloud - in the example above it is everything from the first `o` to the last `=`
    - If multiple `[AWS]` lines appear, please follow this guide for one of the codes, and if it doesn't work then try another one
  - The `[BLE]` line is the scene code for bluetooth - in the example above it is much shorter than the cloud code
- Paste the AWS code (and the BLE code, if you have one) into the configuration boxes as per the [guide below](https://github.com/homebridge-plugins/homebridge-govee/wiki/Scene%2C-Music%2C-DIY-Modes/#step-2-configure-the-code) starting at `Step 2: Configure The Code` and continue in this section
  - Note, since the screenshot, the UI has been updated to make it clear where to put the AWS and BLE code for a single Govee mode
- Once the scene is working via the Eve app, you can delete the 'Tap to Run' you made in the Govee app
- You can repeat this process for different scenes you wish to set up

## Step 2: Configure The Code

You can use the plugin settings within Homebridge/HOOBS UI to enter the code found above. Within the 'Light Devices' section you should set up an entry for your device, open the 'Custom Scenes/Modes' section inside the entry, and then configure your code as shown:

![Example settings screen](https://github.com/homebridge-plugins/homebridge-govee/assets/43026681/597d78a6-4b06-407f-be2c-07872be8001d)

Enter the AWS code for each scene. You can also add the BLE code for the same scene - a BLE code on its own does not create a button or switch. You can also choose whether to expose this scene as:
- an Eve button which can be used to create HomeKit scenes (see next section)
- an Accessory (HomeKit) switch within the accessory

The plugin offers the option for sixteen different codes with a naming scheme for four scenes, two music modes, two video modes, four DIY modes and four segmented light modes. This is just a naming scheme for ease - any code can go in any section.

Save your config and restart the plugin.

The next two steps are only needed if you do not expose the scene as an `Accessory Switch`.

## Step 3: The Eve App

When the plugin restarts, it will add buttons for each of the codes that you have entered in the configuration. These buttons are **only** visible in the Eve app and can be seen when clicking on the corresponding accessory.

The plugin will also add an extra button called 'Colour Mode' that can be used to revert the device back to colour mode.

![Eve App](https://user-images.githubusercontent.com/43026681/129170922-466a296b-b098-4cfc-9164-3ef45f48242e.jpg)

Turning one of the buttons ON sends a command to the device to switch to this mode. The button you pressed stays ON to show the active mode, and the other buttons switch OFF about a second later. Changing the colour of the light switches all the buttons OFF and turns the 'Colour Mode' button ON.

## Step 4: Creating HomeKit scenes

You can create scenes within the Eve app so you can access these Govee modes from within the Home app itself. From the Eve app:

* Click the 'Automation' tab at the bottom of the app and make sure you are then on the 'Scenes' tab at the top
* Click on 'Add Scene'
* Click on 'Add Actions', choose the accessory, and click on the button for the scene and make sure the value is 'ON'
* Click on 'Add' at the top of the screen
* Click on 'Next' at the top of the screen
* Enter a name for the scene (and an icon!) and click on 'Done' at the top of the screen
* The scene should now be created and if you open the Home app the scene should be visible in the room where the device is located

## Scene Selector

As well as the codes above, the plugin can offer a device's scenes in a dropdown list in the Home app, without needing any scene codes:

- In the plugin settings, add an entry for your device in the 'Light Devices' section (or the 'Ice Maker Devices' section), then tick one or more of:
  - 'Scene Selector: Scenes' - the device's preset scenes. For lights, this needs either your Govee username and password (the scenes are then sent over LAN or AWS), or a Govee API key. For ice makers, it needs a Govee API key
  - 'Scene Selector: Snapshots' - the snapshots you have saved in the Govee app. Needs a Govee API key
  - 'Scene Selector: DIY Scenes' - the DIY scenes you have made in the Govee app. Needs a Govee API key
  - 'Scene Selector: Tap-to-Run' - the device's scenes from your 'Tap to Run' commands in the Govee app. Lights only. Needs your Govee username and password
  - 'Scene Selector: TV Sync / Video Modes' - the Movie and Game modes. H2A41 only for now. Needs your Govee username and password
- See [[OpenAPI Control|OpenAPI-Control]] for how to get a Govee API key
- For lights, the easy way to choose scenes is the **Scene Picker** tab in the plugin settings (v11.42.0 or later). Pick a light, tick the scenes you want, then press **Save**. This also turns on the scene selector for that light. If you tick nothing, all scenes are shown
- Restart Homebridge
- The scene selector is a separate TV-style accessory. It does not appear in the Home app by itself - you add it manually, using the setup code of the bridge
- HomeKit allows a limited number of entries in one dropdown. If the device has more scenes than this, the plugin keeps the first ones, with snapshots and DIY scenes first, and says so in the log

## Tap-to-Run Switches

Turn on 'Tap-to-Run Switches' in the 'Advanced Settings' section to get a HomeKit switch for each 'Tap to Run' you made in the Govee app (v11.42.0 or later).

- It works for a 'Tap to Run' that sets a scene, DIY or music mode on a light. Ones that only turn a light on or off are skipped
- No scene codes are needed
- It needs your Govee username and password, and LAN or AWS control
- The switch turns itself off after about a second
