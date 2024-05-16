# WearCast | Wiki

[[_TOC_]]

## Project Description

The project _“WearCast”_ is a two-tier system designed to give the user suggestions for appropriate clothing based on current weather conditions. 

Using sensors integrated with a Wio Terminal the system is able to gather raw data of different weather parameters such as temperature and humidity. These sensors continuously gather data on the surrounding environment, which is processed and then transmitted to a website to be displayed as separate sensor values. The system is also connected to a LED sensor that changes colors to red or blue to visually represent the temperature.

In addition to these functionalities, the project integrates the WeatherOpenMap API to access current weather conditions. This API allows the system to dynamically display weather icons on the website homepage, reflecting the real-time weather.

By analyzing and displaying these values, the user can access the weather data alongside tailored clothing suggestions and empowering messages. This ensures that the user is always well-prepared and fashionably attired for any weather scenario.

## Dependencies and Requirements

Before the installation process (found in Readme) described in the Readme, the following list of dependencies needs to be installed.

1. [Wio Seeed Terminal](https://www.seeedstudio.com/Wio-Terminal-p-4509.html)
2. [Arduino IDE](https://www.arduino.cc/en/software)
3. Wio Terminal [**Board Library**](https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json) (Read more information [here](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/#getting-started))
4. A collection of **Arduino libraries**: (You can download the zip file from the GitHub repository and manually add it to your Arduino IDE. For some of them, you can simply search for their name in the library manager of Arduino IDE.)
   * Seeed Arduino [rpcWifi](https://github.com/Seeed-Studio/Seeed_Arduino_rpcWiFi)
   * Seeed Arduino [rpcUnified](https://github.com/Seeed-Studio/Seeed_Arduino_rpcUnified)
   * Seeed Arduino [SFUD](https://github.com/Seeed-Studio/Seeed_Arduino_SFUD)
   * Seeed Arduino [fs](https://github.com/Seeed-Studio/Seeed_Arduino_FS)
   * [PubSubClient](https://github.com/knolleary/pubsubclient)
   * Grove [Temperature and Humidity](https://github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor) sensor
   * Seeed Arduino [LCD](https://github.com/Seeed-Studio/Seeed_Arduino_LCD)
   * [Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)
5. Wio Terminal **Grove Sensors**:
   * The list of the required sensors can be obtained from [here](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/Home#system-sensors).
6. [**Git**](https://git-scm.com/downloads) is required to be installed for cloning the repository

## System Sensors

<table>
<tr>
<th>Sensor</th>
<th>URL</th>
</tr>
<tr>
<td>

<details>
<summary>Grove - Temperature & Humidity Sensor (DHT11)</summary>

This sensor will only be used for measuring the humidity as we will use a [separate sensor](https://wiki.seeedstudio.com/Grove-Temperature_Sensor_V1.2/) to measure temperature

</details>

</td>
<td>

[Temperature & Humidity Sensor | Seeed Studio Wiki](https://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor/)
</td>
</tr>
<tr>
<td>

<details>
<summary>Grove - Temperature Sensor V1.2</summary>

The reason why we chose to have a separate sensor to measure temperature is that the [combined sensor](https://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor/) does not measure temperatures below 0 degrees

</details>

</td>
<td>

[Temperature Sensor | Seeed Studio Wiki](https://wiki.seeedstudio.com/Grove-Temperature_Sensor_V1.2/)
</td>
</tr>
<tr>
<td>

<details>
<summary>Grove - RGB LED Stick</summary>
 (10 - WS2813 Mini)
</details>

</td>
<td>

[RGB LED Stick | Seeed Studio Wiki](https://wiki.seeedstudio.com/Grove-RGB_LED_Stick-10-WS2813_Mini/)
</td>
</tr>
</table>

## Milestones

This project has three main milestones:

1. Milestone v1.0 for [Sprint 1](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-1)
2. Milestone v1.5 for [Sprint 2](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-2)
3. Milestone v2.0 for [Sprint 2](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-2)

#### System Requirements

→ [Sprint 1 Requirements](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-1#list-of-requirements) | R1, R2, R3, R4

→ [Sprint 2 Requirements](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-2#list-of-requirements) | R5, R6, R7, R8

## System Architecture

[System Architecture Diagram](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/System-Architecture-Diagram)