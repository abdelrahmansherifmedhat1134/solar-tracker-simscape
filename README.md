# Solar tracker: Simscape model and analog hardware

Single-axis solar tracker that turns a panel toward the brighter of two LDRs, built from analog parts (no microcontroller) and modelled in Simulink/Simscape. Team project for CSE271s System Dynamics and Control Components, Ain Shams University, Spring 2025 (Team 21).

**Demo video:** [Google Drive](https://drive.google.com/file/d/1gP1Dg0w1MT8Z9ecx0gC_5pl7ABuYOCqs/view) · project video in [`media/project-video.mp4`](media/project-video.mp4)

## How it works

```mermaid
flowchart LR
  LDR[2 × LDR<br/>voltage dividers] --> BUF[Op-amp buffers]
  BUF --> DIFF[Differential amplifier]
  DIFF --> FWR[Precision full-wave rectifier<br/>absolute error]
  FWR --> PWM[555 timers<br/>PWM]
  DIFF --> HWR[Half-wave rectifiers<br/>direction]
  PWM -- enable --> HB[L293 H-bridge]
  HWR --> HB
  HB --> M[DC motor + panel]
```

- **Varying-speed version:** the larger the light difference between the LDRs, the higher the PWM duty cycle and the faster the motor turns.
- **Constant-speed version:** no PWM and no precision rectifier; a single 555 timer drives the H-bridge.

Parts: LM358 op-amps, L293 motor driver, NE555 timers, LDRs, diodes, resistors, potentiometers, capacitors, breadboard.

## My role (Abdelrahman Sherif)

- Built the full hardware circuit
- Op-amp, signal and PWM calculations
- Simscape model: the PWM + H-bridge block, and fixes to the op-amp signal conditioning (about a quarter of the model)

## Files

| File | Contents |
|---|---|
| [`models/final_specific.slx`](models/final_specific.slx) | Final Simscape model |
| [`models/final_simplified_hystersis.slx`](models/final_simplified_hystersis.slx) | Simplified final model with hysteresis |
| [`models/test12.slx`](models/test12.slx) | Earlier test model |
| [`docs/solar-tracker-system-report.pdf`](docs/solar-tracker-system-report.pdf) | Team report: block diagrams, schematics, solver settings, results |
| [`media/project-video.mp4`](media/project-video.mp4) | Project video (2 MB) |

## How to run

Open a model in MATLAB/Simulink **R2024a or newer** with Simscape and Simscape Electrical, then press Run. The report uses a local trapezoidal solver with a 7 µs sample time and fixed-cost runtime consistency for the 555-timer blocks.

## Team 21

Anas Abdulla Mohamed, Hamza Khaled Ahmed, Muhammad Safey Eldeen Ahmad, Zeyad Osama Mohamed, Omar Ashraf Abdelhamid, Abdelrahman Sherif Medhat, Omar Khaled Abdelaty, Omar Ahmed Hassan, Zeyad Mohamed Abdelhamid, Mina Emad Ibrahim.

## License

[MIT](LICENSE)
