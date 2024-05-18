
## Week 6 Risk Tree

```mermaid
    graph TD

    R6[Iteration 6 Risks]
    R6 --> R6_1[Setting up the development environment to function optimally with VS Code]
    R6_1 --> C6_1[Configuration Issues]
    R6_1 --> C6_2[Extension Conflicts]
    C6_1 --> O6_1[Setup Delays]
    C6_2 --> O6_2[Reduced Efficiency]

    R6 --> R6_2[IntelliSense Not Working for Pushing to Wio Terminal]
    R6_2 --> C6_3[Incomplete Setup]
    R6_2 --> C6_4[Compatibility Issues]
    C6_3 --> O6_3[Development Frustration]
    C6_4 --> O6_4[Need for Workarounds]

    R6 --> R6_3[Establishing connectivity for all sensors]
    R6_3 --> C6_5[Hardware Conflicts]
    C6_5 --> O6_5[Sensor Malfunction]

    R6 --> R6_4[Working with New Frameworks and Libraries]
    R6_4 --> C6_7[Lack of Documentation]
    C6_7 --> O6_7[Increased Development Time]
    C6_7 --> O6_8[Potential Bugs]
```