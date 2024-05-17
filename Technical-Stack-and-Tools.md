[[_TOC_]]

## **Wio Terminal: Powered by C++ and Arduino IDE**

### C++

The Wio Terminal uses C++, a powerful and versatile programming language, for its development. C++ offers exceptional performance, which is crucial for the Wio Terminal's hardware limitations. Additionally, the vast amount of C++ learning resources and libraries available were valuable assets for the development team, especially considering their limited experience with microcontrollers.

### Arduino IDE

For coding, the team chose Arduino IDE, a user-friendly environment well-suited for working with the Wio Terminal. It allows writing C/C++ code and creating various file types (.ino, .cpp, and .h) to build the program.

Several factors contributed to selecting Arduino IDE:

* **Native Support:** The Wio Terminal is directly supported by Arduino IDE, simplifying the development process.
* **Official Recommendation:** Arduino's official documentation also recommends using Arduino IDE for Wio Terminal projects.
* **Library Management:** The IDE offers a convenient way to install and manage Arduino libraries, essential for expanding functionalities. Upgrading or downgrading libraries for testing becomes effortless.
* **Learning Resources:** The Arduino community provides ample documentation and tutorials, along with example sketches within the IDE itself. This wealth of resources ensures a smooth learning curve for beginners in microcontroller development.

## WearCast Website: An Interface for Users

As a part of our two-tier system, we developed a website for the user end. We used HTML, CSS, and JavaScript, as well as NPM (Node Package Manager) to create and run the automated build of the web part. For now, the website is not hosted on a server, rather it runs locally.

The majority of team members had very limited or no experience with HTML and CSS, and JavaScript was totally new to almost every member. This led us to read a lot of resources and conduct a lot of research in this area to manage developing a website. One of our main resources for self-learning that helped us a lot was W3Schools.

## **MQTT: Enabling Communication for WearCast**

WearCast utilizes MQTT, a lightweight messaging protocol, for communication between the Wio Terminal and the web application. This choice aligns perfectly with the project's limitations, as MQTT's efficiency is ideal for the Wio Terminal's hardware constraints.

Furthermore, MQTT's "publish-subscribe" architecture is a great fit. It allows for clear separation of sensor readings and other messages by assigning them specific topics. This structure simplifies data organization and retrieval.

The team's familiarity with MQTT, gained through workshops and lectures, facilitated a smooth learning curve for implementing it within WearCast. The well-documented nature of MQTT further ensured a streamlined development process.

## Git

## Miro