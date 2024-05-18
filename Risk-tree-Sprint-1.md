# Week 4 Risk Tree

```mermaid
graph TD
    R[Week 4 Risks]
    R --> R1[Concerned about Start Point]
    R1 --> C1[Unclear Requirements]
    R1 --> C2[Insufficient Planning]
    R1 --> C3[Lack of Resources]
    C1 --> O1[Delayed Start]
    C2 --> O2[Rework]
    C3 --> O3[Missed Deadlines]

    R --> R2[Sickness]
    R2 --> C4[Team Member Illness]
    R2 --> C5[Extended Sick Leave]
    R2 --> C6[Insufficient Backup]
    C4 --> O4[Reduced Productivity]
    C5 --> O5[Project Delay]
    C6 --> O6[Increased Workload]

    R --> R3[Concerned about Using C++]
    R3 --> C7[Lack of Expertise]
    R3 --> C8[Steep Learning Curve]
    R3 --> C9[Compatibility Issues]
    C7 --> O7[Low Quality Code]
    C8 --> O8[Extended Development Time]
    C9 --> O9[Integration Problems]