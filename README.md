# Rectifier and Zener Diode Voltage Regulator

## Aim
To study half-wave and full-wave rectifiers with and without capacitor filters, calculate ripple factor and rectification efficiency, and test a Zener-diode voltage regulator for variable load.

## Apparatus Required
Step-down isolated AC supply, 1N4007 diodes, Zener diode (5.1 V), resistors, capacitor, breadboard, connecting wires and multimeter/CRO.

## Procedure / Algorithm
1. Assemble the half-wave rectifier and note the output voltage without a filter.
2. Connect a capacitor across the load and record the filtered output.
3. Repeat the observations using a full-wave bridge rectifier.
4. Calculate ripple factor and rectification efficiency.
5. Assemble the Zener regulator. Change the load resistance and record output voltage.
6. Ensure diode current and power ratings are not exceeded.

## Circuit Diagrams

### 1. Half-wave rectifier
<img width="1781" height="812" alt="half-wave-rectifier" src="https://github.com/user-attachments/assets/23f17e0f-b40c-49e7-a746-e3a0205435c4" />


### 2. Full-wave bridge rectifier
<img width="1781" height="812" alt="full-wave-bridge" src="https://github.com/user-attachments/assets/492b2baf-6107-42b2-84c3-85448e1043cf" />


### 3. Zener voltage regulator
<img width="1781" height="812" alt="zener-regulator" src="https://github.com/user-attachments/assets/dd33094f-417d-4246-ad3b-405bbd4a80a6" />


*For filtered operation, connect the capacitor in parallel with the load resistor.*

## Tabulation

### Rectifier readings (illustrative sample data)

| Rectifier | Filter | Vdc (V) | Ripple AC rms (V) | Ripple factor |
|---|---|---:|---:|---:|
| Half-wave | No | 3.18 | 3.85 | 1.21 |
| Half-wave | Yes | 8.00 | 0.80 | 0.10 |
| Full-wave | No | 6.36 | 3.07 | 0.48 |
| Full-wave | Yes | 8.80 | 0.40 | 0.045 |

### Zener regulator readings (illustrative sample data)

| Vin (V) | RL (Ω) | Vout (V) |
|---:|---:|---:|
| 12 | 1000 | 5.10 |
| 12 | 680 | 5.08 |
| 12 | 470 | 5.05 |

## Manual Calculation

**1. Ripple factor**

Formula: `r = Vac(rms) / Vdc`

- Half-wave (without filter): `r = 3.85 / 3.18 = 1.21`
- Full-wave (without filter): `r = 3.07 / 6.36 = 0.48`
- Half-wave (with filter): `r = 0.80 / 8.00 = 0.10`
- Full-wave (with filter): `r = 0.40 / 8.80 = 0.045`

**2. Rectification efficiency**

Formula: `η = (Pdc / Pac) × 100`

For ideal unfiltered rectifiers:
- Half-wave: `η ≈ 40.6%`
- Full-wave: `η ≈ 81.2%`

**3. Zener regulator sample calculation**

Take `Vin = 12 V`, `VZ = 5.1 V`, `RS = 330 Ω`, `RL = 1000 Ω`.

`IL = Vout / RL = 5.1 / 1000 = 5.1 mA`

`IS = (Vin − VZ) / RS = (12 − 5.1) / 330 = 20.9 mA`

`IZ = IS − IL = 20.9 − 5.1 = 15.8 mA`

`PZ = VZ × IZ = 5.1 × 0.0158 = 0.081 W`

The sample Zener power is approximately `0.081 W`. Confirm that the selected diode's rated power and current limits are suitable.

## Result
Half-wave and full-wave rectifier operation was studied with and without a capacitor filter. The sample calculations show that filtering reduces ripple and that the full-wave rectifier has better unfiltered performance. The Zener regulator maintained an approximately constant output for the sample load changes.

---
**Note:** All tabulated readings are illustrative sample data for demonstrating calculations. Replace them with actual laboratory readings before submitting the record. Use an isolated low-voltage AC source; never connect these circuits directly to mains.
