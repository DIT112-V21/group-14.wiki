## **`Login page`**

Before starting our program, you should enter your username and password in their respective fields. 
There is currently no user database, thus any inputs work. The login page is for at the moment just a proof of concept

![start page](https://i.imgur.com/LSibB3h.png )

After that, press “Login” to continue... 

***

## **`Main page`**

When you will be redirected to “The main page”, you will see the default settings of Darkness McCroc:

![](https://i.imgur.com/OnvxkM9.png )

Here you can choose, which function you want to use :
* If you want to start controlling the car - click “**Connect to car**”
* If  for some reason, you will not like the style of background music, you can change it on “**Settings**” page
* If you want to change your profile or log out - click “**Log out**”
* In case you want to learn more about the developers of the app, you may visit “**Credits**”

***

## **`Connect to car page`**

**Image:1**
![Image:1](https://i.imgur.com/OyuxqeW.png )

Once you have launched the SMCE emulator and compiled the file found in the Arduino folder, you will be able to see the camera when you are on the connect to car page. Once the camera is visible, you are able to control the car using the **W, A, S, D keys** on the keyboard or the **right joystick** on the controller. 

In addition to seeing the camera, you also receive data from the car as you are controlling it. The data consists of the **speed, angle, manual mode, gear, distance, cruise control, and charge**. The charge is set to a constant 100% since the car gets constant power.

To get help tips as seen in image 3, you can hover on speed, manual mode, and cruise control to view the controls if forgotten.

The data can differ if you choose different modes, these changing modes are **manual mode, gear, and cruise control**.

In default all these modes are turned off, to activate 

**Manual mode**: Press M to activate, Shift to go up a gear, Ctrl to go down a gear, and press N to deactivate.

**Gear**: It will state “automatic” as default. When manual mode is activated it will show the gear that you are driving in as you upshift or downshift. 

**Cruise control**: Press C to activate, then press W to set the speed and release when satisfied with the speed. To deactivate press C or S.

The switch view button that can be pressed on the page will swap screens to the AI screen as seen in image 2.

**Image:2**
![Image:2](https://i.imgur.com/vJNTp27.png)

In the current version of this application object detection only works for trees, and the screen would update every 2 seconds.

**Image:3**
![Image:3](https://i.imgur.com/scZl4rj.png)

***

## **`Settings page`**

First of all, we recommend you to set up this app as your wish and click “Settings”

![](https://i.imgur.com/qt7g5MA.png )

Here you can change the style to Dark mode, mute, or set the volume for the music. 

The settings button is visible on the main screen in the application. Once the settings buttons have been pressed, you will have three different options on the page: toggle buttons and one is a slider. 

The first toggle button is mute music, once it has been pressed on the music will be muted throughout the whole application.

The second toggle button is dark mode, which as the name says the application will change the theme color to a darker shade for easier use in darker atmospheres.

The third option is the volume slider, by default the music will be playing at 25% through the application. You may adjust the music volume to your liking by using the slider.
The settings are reset to default when relaunching the application.

