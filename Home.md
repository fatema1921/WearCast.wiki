# WearCast | Wiki

[[_TOC_]]

## Project Description

The project _“WearCast”_ is a two-tier system designed to give the user suggestions for appropriate clothing based on current weather conditions. 

Using sensors integrated with a Wio Terminal the system is able to gather raw data of different weather parameters such as temperature and humidity. These sensors continuously gather data on the surrounding environment, which is processed and then transmitted to a desktop application to be displayed as separate sensor values. The system is connected to LED sensor and it adjust the colour of it to red or blue to visually represent the temperature. 


By analyzing and displaying these values, the user can access the weather data alongside tailored clothing suggestions and empowering massages. This ensures that the user is always well-prepared and fashionably attired for any weather scenario with a high confidence.

## System Sensors

<table>
<tr>
<th>Sensor</th>
<th>URL</th>
</tr>
<tr>
<td>Grove - Light Sensor</td>
<td>

[Light Sensor | Seeed Studio Wiki](https://wiki.seeedstudio.com/Grove-Light_Sensor/)
</td>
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
<td>Grove - Water Sensor</td>
<td>

[Water Sensor | Seeed Studio Wiki](https://wiki.seeedstudio.com/Grove-Water_Sensor/)
</td>
</tr>
</table>

## Milestones

This project has three main milestones:

1. Milestone v1.0 for [Sprint 1](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-1)
2. Milestone %"Sprint 2" for [Sprint 2](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-2)

#### System Requirements

→ [Sprint 1 Requirements](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-1#list-of-requirements) | R1, R2, R3, R4

→ [Sprint 2 Requirements](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/Sprint-2#list-of-requirements) | R5, R6

## System Architecture

[System Architecture Diagram](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/System-Architecture-Diagram)