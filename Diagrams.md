```mermaid
flowchart TD
    A(fa:fa-user Téléverbier SA) -->|Contains| B(fa:fa-user Bruson)
    A -->|Sectorizes| B
    A -->|Contains| C(fa:fa-user Verbier)
    A -->|Sectorizes| C
    A -->|Contains| D(fa:fa-user Mont-Fort)
    A -->|Sectorizes| D
    A -->|Contains| E(fa:fa-user ...)
    A -->|Sectorizes| E

    B -->|Contains| N(fa:fa-user Grand-Tsai)
    B -->|Partitions| N
    B -->|Contains| O(fa:fa-user Moay)
    B -->|Partitions| O
    B -->|Contains| P(fa:fa-user La Pasay)
    B -->|Partitions| P
    B -->|Contains| Q(fa:fa-user Mayens de Bruson)
    B -->|Partitions| Q

    N -->|Contains| X(fa:fa-building TCD8 - Châble)
    N -->|Contains| Y(fa:fa-building La Côt)

    O -->|Contains| Z(fa:fa-building ...)
```