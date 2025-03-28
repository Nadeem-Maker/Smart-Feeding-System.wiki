## Wiring Diagram

```plantuml
@startuml
component "Raspberry Pi" as pi
component "Camera" as cam
component "Load Cell" as lc
component "Stepper Motor" as motor

pi --> cam : USB
pi --> lc : GPIO 5,6
pi --> motor : GPIO 17,27
@enduml