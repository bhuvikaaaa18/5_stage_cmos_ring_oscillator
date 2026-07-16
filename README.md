# 5-Stage CMOS Ring Oscillator using 180 nm PTM BSIM3

A 5-stage CMOS Ring Oscillator designed and characterized in **LTspice** using the **180 nm PTM BSIM3** technology model. The project includes transient analysis, FFT, supply voltage characterization, and temperature characterization to evaluate oscillator performance.

---

## Features

- 5-stage CMOS Ring Oscillator
- 180 nm PTM BSIM3 Technology
- LTspice Simulation
- Transient Analysis
- Oscillation Frequency Measurement
- Propagation Delay Calculation
- Average Current & Power Measurement
- Rise and Fall Time Analysis
- FFT Spectrum Analysis
- Supply Voltage (VDD) Characterization
- Temperature Characterization

---

## Theory

A ring oscillator consists of an **odd number of CMOS inverters** connected in a feedback loop.

Because each inverter introduces a finite propagation delay, the signal continuously toggles, producing oscillation without requiring an external clock.

The oscillation frequency is

\[
f=\frac{1}{2Nt_p}
\]

where

- **N** = Number of inverter stages
- **tp** = Propagation delay of one inverter

---

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Technology | 180 nm PTM BSIM3 |
| Simulator | LTspice XVII |
| Supply Voltage | 1.8 V |
| PMOS W/L | 1.0 µm / 180 nm |
| NMOS W/L | 0.4 µm / 180 nm |
| Number of Stages | 5 |

---

## Results

| Parameter | Value |
|-----------|-------|
| Frequency | **1.739 GHz** |
| Period | **574.86 ps** |
| Propagation Delay | **57.5 ps** |
| Average Current | **86.15 µA** |
| Average Power | **155.06 µW** |
| Rise Time | **73.11 ps** |
| Fall Time | **83.99 ps** |

---

## Supply Voltage Characterization

| VDD (V) | Frequency (GHz) | Power (µW) |
|---------:|----------------:|-----------:|
| 1.4 | 1.183 | 80.0 |
| 1.6 | 1.473 | 115.2 |
| 1.8 | 1.739 | 155.1 |
| 2.0 | 1.982 | 199.3 |

### Frequency vs VDD

![Frequency vs VDD](Images/VDD_vs_Frequency.png)

### Power vs VDD

![Power vs VDD](Images/VDD_vs_Power.png)

---

## Temperature Characterization

| Temperature (°C) | Frequency (GHz) | Power (µW) |
|-----------------:|----------------:|-----------:|
| -40 | 2.373 | 212.2 |
| 27 | 1.736 | 155.7 |
| 85 | 1.390 | 125.0 |
| 125 | 1.214 | 109.5 |

### Frequency vs Temperature

![Frequency vs Temperature](Images/Temperature_vs_Frequency.png)

### Power vs Temperature

![Power vs Temperature](Images/Temperature_vs_Power.png)

---

## FFT Analysis

FFT analysis confirms

- Fundamental frequency ≈ **1.74 GHz**
- Presence of expected odd harmonics
- Harmonic amplitudes decrease with frequency

![FFT](Images/FFT_Analysis.png)

---

## Project Structure

```
5-Stage-Ring-Oscillator-180nm-LTspice
│
├── README.md
├── LICENSE
├── .gitignore
│
├── LTspice
│   ├── Ring_Oscillator.asc
│   └── Ring_Oscillator.raw
│
├── Images
│   ├── Schematic.png
│   ├── Transient_Waveform.png
│   ├── FFT_Analysis.png
│   ├── VDD_vs_Frequency.png
│   ├── VDD_vs_Power.png
│   ├── Temperature_vs_Frequency.png
│   └── Temperature_vs_Power.png
│
├── Results
│   ├── Measurements.txt
│   └── Characterization_Tables.pdf
│
└── Docs
    └── Project_Documentation.md
```

---

## Software Used

- LTspice XVII
- 180 nm PTM BSIM3 Device Models

---

## Future Improvements

- Current-Starved Ring Oscillator
- Voltage-Controlled Oscillator (VCO)
- Process Corner Analysis
- Monte Carlo Analysis
- Cadence Virtuoso Layout
- Post-Layout Simulation

---

## Author

**Bhuvikaa**

Engineering Student | VLSI & Analog IC Design