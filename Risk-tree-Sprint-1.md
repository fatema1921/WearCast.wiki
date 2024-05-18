# Risk Trees for Iterations

## Week 4 Risk Tree

```mermaid
graph TD
    R4[Iteration 4 Risks]
    R4 --> R4_1[Concerned about Start Point]
    R4_1 --> C4_1[Unclear Requirements]
    R4_1 --> C4_3[Lack of Resources]
    C4_1 --> O4_1[Updated Requirements]
    C4_3 --> O4_3[Delayed Start]

    R4 --> R4_2[Sickness]
    R4_2 --> C4_4[Team Member Illness]
    R4_2 --> C4_5[Extended Sick Leave]
    R4_2 --> C4_6[Insufficient Backup]
    C4_4 --> O4_4[Reduced Productivity]
    C4_5 --> O4_5[Project Delay]
    C4_6 --> O4_6[Increased Workload]

    R4 --> R4_3[Concerned about Using C++]
    R4_3 --> C4_7[Lack of Expertise]
    C4_7 --> O4_7[Extended Development Time]



