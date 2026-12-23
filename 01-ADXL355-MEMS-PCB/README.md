# ADXL355 – 3-Axis MEMS Accelerometer PCB Design

## Project Overview

This project focuses on the schematic design and PCB development of a dedicated electronic board based on the **ADXL355**, a high-precision, low-noise, 3-axis MEMS digital accelerometer from Analog Devices.

The board integrates the sensor, its power management circuitry, and the necessary communication interfaces. It is designed to provide a reliable hardware platform for measuring acceleration along the X, Y, and Z axes.

The PCB was designed using **Altium Designer**, from component selection and schematic capture to PCB layout and design rule verification.

> **Project status:** PCB design completed. Manufacturing and hardware validation are planned as future steps.

## Project Objectives

- Design a dedicated PCB for the ADXL355 accelerometer.
- Develop a regulated power supply architecture.
- Integrate the required voltage regulation stages.
- Configure the sensor for I²C communication.
- Design a compact and organized PCB layout.
- Perform electrical rule checks and PCB design rule checks.

## Hardware Architecture

The board is based on three main integrated circuits:

| Component | Function |
|---|---|
| ADXL355BEZ-RL | 3-axis digital MEMS accelerometer |
| TPS62162DSGR | Buck converter: 5 V to 3.3 V |
| TPS7A2018PDBVR | LDO regulator: 3.3 V to 1.8 V |

### 1. Power Supply Architecture

The board uses a two-stage voltage regulation architecture.

**Input voltage: 5 V**

- The TPS62162 buck converter generates a regulated 3.3 V output.
- The 3.3 V rail supplies the ADXL355 digital interface (VDDIO).
- The 3.3 V rail also supplies the input of the TPS7A2018 LDO.
- The LDO generates the 1.8 V supply used by the ADXL355 internal analog and digital domains (V1P8ANA and V1P8DIG).

The ADXL355 is configured for an external 1.8 V supply, with its VSUPPLY pin connected to ground to bypass its internal regulators.

**Power architecture:**

```text
             +5 V INPUT
                  |
                  v
          TPS62162 Buck Converter
                  |
                  v
               +3.3 V
              /      \
             /        \
            v          v
       ADXL355       TPS7A2018
        VDDIO          LDO
                        |
                        v
                     +1.8 V
                    /      \
                   v        v
               V1P8DIG   V1P8ANA
```

### 2. Sensor and Communication Interface

The ADXL355 provides digital acceleration measurements along three axes:

- X-axis
- Y-axis
- Z-axis

The sensor supports SPI and I²C communication. In this project, the **I²C interface** is used.

The communication signals are routed to an external connector:

| ADXL355 Pin | Function |
|---|---|
| CS/SCL | I²C Clock |
| MOSI/SDA | I²C Data |
| SCLK/VSSIO | Connected to VSSIO to enable I²C mode |
| MISO/ASEL | I²C address selection |

Pull-up resistors are provided for the I²C communication lines.

**Important:** No microcontroller is integrated into this PCB. An external microcontroller can be connected through the dedicated connector to configure the sensor and retrieve measurement data.

## PCB Design

The PCB was designed in Altium Designer, with particular attention to component placement, power distribution, signal routing, and grounding.

### Three Copper Layers

The PCB uses three copper layers with dedicated functions:

| Layer | Purpose |
|---|---|
| Bottom Layer | Dedicated GND plane |
| Intermediate Layer | Power distribution (+3.3 V and +5 V) |
| Top Layer | Signal routing and remaining connections |

This arrangement helps organize the power distribution and signal connections while providing a dedicated ground plane.

### PCB Design Considerations

- Organized component placement.
- Ground plane implementation.
- Power supply routing.
- Separation and organization of signal connections.
- Local decoupling capacitors near the integrated circuits.
- Routing adapted to the PCB design constraints.

## Design and Verification Workflow

The project was developed through the following stages:

1. Component selection and datasheet analysis.
2. Electronic schematic design.
3. Power supply architecture implementation.
4. I²C interface configuration.
5. PCB component placement.
6. Copper layer configuration and routing.
7. 3D PCB visualization.
8. Electrical and PCB design rule verification.

## Design Verification

The schematic was successfully compiled in Altium Designer.

A Design Rule Check (DRC) was performed after PCB routing.

**DRC Result: 0 violations detected.**

This result indicates that the PCB satisfies the configured design rules. However, it does not replace electrical measurements or functional validation on a manufactured board.

## Tools and Technologies

- **EDA Software:** Altium Designer
- **Circuit Simulation:** LTspice
- **PCB Design:** Multilayer PCB routing and 3D visualization
- **Power Electronics:** Buck converter and LDO regulation
- **Communication:** I²C
- **Hardware:** ADXL355, TPS62162, TPS7A2018


## Future Improvements

The next development steps include:

- PCB manufacturing and assembly.
- Electrical verification of the 5 V, 3.3 V, and 1.8 V power rails.
- Verification of the ADXL355 power-up sequence and external supply configuration according to the manufacturer's datasheet.
- Connection of an external microcontroller.
- I²C communication testing.
- Acquisition and analysis of 3-axis acceleration measurements.

## References

- [Analog Devices – ADXL355 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/adxl354_adxl355.pdf)
- [Analog Devices – ADXL355 Product Page](https://www.analog.com/en/products/adxl355.html)
- [Texas Instruments – TPS62162 Datasheet and Product Information](https://www.ti.com/product/TPS62162)
- [Texas Instruments – TPS7A20 Product Family](https://www.ti.com/product/TPS7A20)

## Author

**Chadha Fraj**  
Electrical Engineering Student – ENIM  
Specialization: Advanced Electronics and New Technologies

