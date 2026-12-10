# Rectifiers and Zener Diode Voltage Regulator

A compact electronics lab project covering half-wave and full-wave rectifiers, capacitor filtering, ripple factor, rectification efficiency, and Zener-diode voltage regulation under variable load.

## 1. Aim

1. Study half-wave and full-wave rectifier circuits.
2. Observe the output with and without a capacitor filter.
3. Calculate ripple factor and rectification efficiency.
4. Implement a Zener-diode voltage regulator and observe its output for different load conditions.

## 2. Components

- Step-down AC transformer or isolated low-voltage AC source
- Rectifier diode(s), such as 1N4007
- Zener diode (choose a rated voltage suitable for the test)
- Load resistors
- Filter capacitor
- Series current-limiting resistor
- Breadboard, connecting wires and multimeter
- Oscilloscope (recommended)

> Safety: Use an isolated, low-voltage AC source. Do not connect a breadboard circuit directly to mains. Check diode polarity, capacitor polarity, resistor power ratings and Zener current limits before powering the circuit.

## 3. Circuit diagrams

- [Half-wave rectifier](circuits/half-wave-rectifier.svg)
- [Full-wave bridge rectifier](circuits/full-wave-bridge.svg)
- [Zener voltage regulator](circuits/zener-regulator.svg)

The capacitor filter is connected in parallel with the load resistor at the rectifier output.

## 4. Working principle

### Half-wave rectifier
A single diode conducts during one half-cycle of the AC input and blocks the other half-cycle. The output is pulsating DC. A capacitor connected across the load charges near the output peak and discharges through the load between peaks, reducing ripple.

### Full-wave bridge rectifier
Four diodes form a bridge. Two diodes conduct during each half-cycle, so both input half-cycles produce load current in the same direction. The ripple frequency is twice the AC supply frequency. A capacitor across the load reduces the remaining ripple.

### Zener voltage regulator
The Zener diode is connected in reverse bias across the load, with a series resistor between the supply and the load/Zener branch. When the Zener operates in its breakdown region, it maintains an approximately constant output voltage while the input and load vary within the permitted current range.

## 5. Important formulae

Let `V_m` be the peak secondary voltage, `f` the AC frequency, `R_L` the load resistance and `C` the filter capacitance.

### Ripple factor

Ripple factor:

`r = V_ac(rms) / V_dc`

For ideal rectifiers without a filter:

- Half-wave: `r = 1.21`
- Full-wave: `r = 0.482`

Approximate ripple factor with a capacitor-input filter:

- Half-wave: `r ≈ 1 / (2√3 f R_L C)`
- Full-wave: `r ≈ 1 / (4√3 f R_L C)`

Use consistent SI units (Hz, ohms, farads). These capacitor-filter expressions are approximations for relatively small ripple.

### Rectification efficiency

`η = (P_dc / P_ac) × 100%`

For a resistive load:

`P_dc = V_dc² / R_L`

For the ideal unfiltered cases, the maximum theoretical efficiencies are approximately:

- Half-wave: `40.6%`
- Full-wave: `81.2%`

Practical values are lower because of diode drops, transformer resistance and other circuit losses. State clearly how `P_ac` is measured or calculated in your experiment.

### Zener regulator

`I_L = V_out / R_L`

`I_S = (V_in - V_Z) / R_S`

`I_Z = I_S - I_L`

For regulation, the Zener current must remain within the diode's specified operating range:

`I_Z(min) ≤ I_Z ≤ I_Z(max)`

The series resistor must limit current safely at the highest input voltage and lightest load. Check the Zener power:

`P_Z = V_Z × I_Z`

Do not exceed the diode's rated power.

## 6. Observation tables

### Rectifier readings

| Circuit | Filter | Input frequency (Hz) | Vdc (V) | Vac,rms (V) | Ripple factor | Efficiency (%) |
|---|---|---:|---:|---:|---:|---:|
| Half-wave | No | | | | | |
| Half-wave | Yes | | | | | |
| Full-wave bridge | No | | | | | |
| Full-wave bridge | Yes | | | | | |

Calculate ripple factor using `r = Vac,rms / Vdc`. Use the same measurement method and instrument settings for all readings.

### Zener regulator readings

| Vin (V) | Zener voltage (V) | Load resistance RL (Ω) | Vout (V) | Load current IL (mA) | Zener current IZ (mA) |
|---:|---:|---:|---:|---:|---:|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Change the load resistance in steps and record whether the output remains approximately constant. Keep the Zener current and power within datasheet limits.

## 7. Expected observations

- A half-wave rectifier produces one output pulse per input cycle.
- A full-wave bridge produces two output pulses per input cycle.
- Adding a suitable capacitor filter reduces output ripple.
- The ideal full-wave rectifier has lower ripple and higher theoretical rectification efficiency than the ideal half-wave rectifier.
- A properly designed Zener regulator maintains an approximately constant output over a limited range of input voltage and load current.

## 8. Result

The half-wave and full-wave rectifier circuits were studied with and without capacitor filters. Ripple factor and rectification efficiency can be calculated from the measured values. The Zener-diode regulator was tested under variable-load conditions to observe its voltage-regulation behaviour.

## 9. Suggested repository structure

```text
rectifier-zener-lab/
├── README.md
├── circuits/
│   ├── half-wave-rectifier.svg
│   ├── full-wave-bridge.svg
│   └── zener-regulator.svg
└── data/
    └── observation-template.csv
```

## 10. References

- Your course/laboratory manual for the prescribed circuit values and procedure.
- Datasheets for the actual rectifier and Zener diodes used.
