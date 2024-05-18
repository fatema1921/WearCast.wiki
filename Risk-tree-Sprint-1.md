# Week 4 Risk Tree

```mermaid
graph TD
    R[Week 4 Risks]
    R --> R1[Concerned about Start Point]
    R1 --> C1[Unclear Requirements]
    R1 --> C3[Lack of Resources]
    C1 --> O1[Updated Requirements]
    C3 --> O3[Delayed Start]

    R --> R2[Sickness]
    R2 --> C4[Team Member Illness]
    R2 --> C5[Extended Sick Leave]
    R2 --> C6[Insufficient Backup]
    C4 --> O4[Reduced Productivity]
    C5 --> O5[Project Delay]
    C6 --> O6[Increased Workload]

    R --> R3[Concerned about Using C++]
    R3 --> C7[Lack of Expertise]
    C7 --> O7[Extended Development Time]
  