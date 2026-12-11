# PCB Thermal Simulation
KiCAD PCB layout thermal simulation using [KiTherm](https://github.com/samerps/KiTherm), from Samer Aldhaher (Thank you!).

# Main Goal
Simulate and analyze the thermal characteristics of a simple LM7805 circuit, with a 12 V input, 5 V output, and load currents of 0.5 A and 1 A, using different configurations of the TO-220 package. After the simulation, validate using practical examples.

# Circuit
Circuit characteristics and thermal assumptions are presented below.

## Schematic
![lm7805-schematic](Img/lm7805-schematic.png)

## PCB Layout
![pcb-7805](Img/pcb-7805.png)
![pcb-7805-lying](Img/pcb-7805-lying.png)
![pcb-7805-heatsink](Img/pcb-7805-heatsink.png)

## Thermal Characteristics

Simulation made using [KiTherm](https://github.com/samerps/KiTherm) v0.3.0. Considering 12V input, 5V output, output current of 100mA (0.7W dissipation for LM7805).

### Tab Up

Real PCB.

![PCB](Img/LM7805-100mA.jpg)

Real thermal measurements

![Thermal](Img/LM7805-100mA-Thermal.jpg)

KiTherm results.

![Simulation](Img/LM7805-100mA-Simulation.png)