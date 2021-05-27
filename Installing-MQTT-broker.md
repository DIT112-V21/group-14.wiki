## Step 1: Install Mosquitto broker

[Click here to go to Mosquitto's website](https://mosquitto.org/download/) and download and set up the latest release.

## Step 2: Start Mosquitto's networking service

To start Mosquitto you might need to open a command prompt window as an administrator and type the following:

```
net start mosquitto
```
_Note: In some cases this step is not necessary. You may check whether you already have the network service running by typing_ ```net start``` _and search for **Mosquitto broker**._ 

## Step 3: Install MQTT Explorer (highly recommended for beginners)

1. What is MQTT Explorer?

MQTT Explorer is a comprehensive MQTT client that provides a structured overview of your MQTT topics.

2. Why MQTT Explorer?

Because its user-friendly interface makes working with devices/services on your broker dead-simple.

3. How to install MQTT Explorer?

[Click here to go to their website](http://mqtt-explorer.com/) and get the latest installer.

## Step 4: Set up an MQTT Connection using MQTT Explorer

Open your MQTT Explorer app. Create a new connection and fill in **_Protocol_**, **_Host_** and **_Port_** input forms as shown in [this picture](https://pasteboard.co/K3OzzoW.png). Lastly, click **_Connect_** to establish the connection.

