# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

# NAME: TAMIZHAN B
# REF NO: 212225230283
---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED:

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1257" height="610" alt="exc" src="https://github.com/user-attachments/assets/f0eab25a-7dd2-4a66-812d-e5dd55197be3" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1067" height="665" alt="excc" src="https://github.com/user-attachments/assets/72a47bd5-9c05-415a-b20a-4c49502f3f4b" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

<img width="411" height="324" alt="ex5ta" src="https://github.com/user-attachments/assets/be477da5-8f14-4fae-9169-4f9d4a8ab5f8" />

### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)

<img width="424" height="324" alt="ex5tam" src="https://github.com/user-attachments/assets/42b8fa0d-0b03-4373-9556-e5819a01c8fb" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1149" height="652" alt="exg" src="https://github.com/user-attachments/assets/e2b70abc-d76a-4b40-a0ef-33ca21a22fe6" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1102" height="611" alt="exgr" src="https://github.com/user-attachments/assets/ac022f22-2f2c-4546-8c64-6e5df281186a" />

**Figure 6:** Load regulation characteristics

# OUTPUT:
<img width="743" height="375" alt="ex5" src="https://github.com/user-attachments/assets/34f0b1a3-415d-40f1-9ad6-76a0ed0ba955" />

<img width="740" height="336" alt="ex5t" src="https://github.com/user-attachments/assets/873473c8-42a6-4785-aaa5-16d1a68a4a8f" />

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
