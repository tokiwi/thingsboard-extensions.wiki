```mermaid
graph TD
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

```mermaid
graph TD
    A(fa:fa-user Téléverbier SA) -->|Sectors| B(fa:fa-user Bruson)
    A -->|Sectors| C(fa:fa-user Verbier)
    A -->|Sectors| D(fa:fa-user Mont-Fort)
    A -->|Sectors| E(fa:fa-user ...)

    B -->|Sites| N(fa:fa-user Mayens de Bruson)
    B -->|Sites| O(fa:fa-user Moay)
    B -->|Sites| P(fa:fa-user La Pasay)
    B -->|Sites| Q(fa:fa-user Grand-Tsai)

    N -->|Contains| X(fa:fa-building TCD8 - Châble)

    O -->|Contains| Z(fa:fa-building ...)

    X -->|Stops| R(fa:fa-building Cabanon inférieur)
    X -->|Stops| S(fa:fa-building CCAR 2)
    X -->|Stops| T(fa:fa-building CCAR 3)
    X -->|Stops| U(fa:fa-building CCAR 4)
    X -->|Stops| V(fa:fa-building CCAR 5)

    R -->|Contains| T1(fa:fa-building Thermostat)
    R -->|Contains| T2(fa:fa-building ...)
```