# LTspice Analogue Circuit Simulations for Everybody

A beginner-friendly collection of analogue electronics simulations and waveforms built in LTspice. Designed to help students visualize how circuits work and to learn circuit simulation step by step.

| Voltage follower LTspice Schematic | Voltage follower (Unity gain buffer) waveform in LTspice |
| :---: | :---: |
| ![Voltage follower LTspice Schematic](assets/voltage-follower-circuit.png) | ![Voltage follower waveform in LTspice](assets/voltage-follower-waveform.png) |

## Why I Created This Repo

When I started a course on analogue electronics, I found it hard to understand how signals could be modified to produce a desired output. I needed a way to understand and appreciate the course better, because analogue electronics is the foundation of nearly all electronics and semiconductor technology found all around us. My lecturer once said all electronics circuits can be replicated using analogue electronics to some degree. Whether or not that is strictly true, it underscores just how fundamental these components remain—even with their limitations.

I learn best visually and need to picture concepts before they truly click. I needed a way to understand how differential amplifiers work and how op-amps can be used to perform addition, subtraction, integration and other mathematical operations. I've also always wanted to learn circuit simulation but  when I opened the simulation interface for LTSpice for the first time I was overwhelmed. I didn't know what most buttons could do and I couldn't configure any simulation instruction. I came back to LTSpice some weeks ago with a little more confidence and I started simulating op-amp circuits. As I drew the schematic and simulated the circuits, I only used the tools I needed. It didn't feel overwhelming anymore and every new tool or function I learned how to use was implemented only because I needed it. I saw the beautiful waveforms I felt I was years away from being able to simulate - and my coursework began to make sense. 

![Inverting summing amplifier](inverting-summing-amplifier/inverting-summing-amp-waveform.png)


I created this GitHub repository to document my LTspice journey. My wish is for anyone out there to find the areas I could improve on and contribute to the projects. This documentation could also inspire new LTspice users like me who might feel overwhelmed when learning LTspice for the first time.
## Getting Started (For Beginners)

If you are opening LTspice for the first time, here is how to run these simulations:
1. Download and install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
2. Clone or download this repository (**Code > Download ZIP**).
3. Open any `.asc` file in LTspice.
4. Click the **Run** icon (the small play button) and click on the wire/node you want to probe to see the waveform.

## Circuits Covered

| # | Circuit | Description | Files |
| :-: | :--- | :--- | :--- |
| 1 | **Unity Gain Buffer (Voltage Follower)** | Buffers a signal with a gain of 1 | [Voltage follower](./voltage-follower) |
| 2 | **Inverting Op-Amp** | Amplifies and inverts the input signal | [Inverting op-amp](./inverting-op-amp) |
| 3 | **Non-Inverting Op-Amp** | Amplifies the input signal in phase | [Non-Inverting op-amp amplifier](./non-inverting-op-amp) |
| 4 | **Inverting Summing Amplifier** | Adds multiple input voltages together (inverted) | [Inverting summing op-amp](./inverting-summing-amplifier) |
| 5 | **Non-Inverting Summing Amplifier** | Adds multiple input voltages together (in phase) | [Non-inverting summing op-amp](./non-inverting-summing-amplifier) |
| 6 | **Differential Amplifier** | Amplifies the difference between two signals | [Differential amplifier](./differential-amplifier) |
| 7 | **Instrumentation Amplifier** | High-gain differential amp for very small signals | [Instrumentation amplifier](./instrumentation-amplifier) |
| 8 | **Differentiator Amplifier** | Outputs a signal proportional to the rate of change | [Differentiator amplifier](./differentiator-amplifier) |
| 9 | **Integrator Amplifier** | Outputs a signal proportional to the integral of input | [Integrator amplifier](./integrator-amplifier) |

![Instrumentation amplifier](instrumentation-amplifier/in-amp-circuit.png)

## How to Contribute

Contributions from beginners and experienced engineers alike are welcome! Here are a few ways you can help:
- **Suggest improvements:** Found a better way to wire a schematic or configure a `.tran` directive? Open an [Issue](https://github.com/qahsishaq/LTspice-Analogue-Circuit-Simulations/issues) or submit a [Pull Request](https://github.com/qahsishaq/LTspice-Analogue-Circuit-Simulations/pulls).
- **Add new circuits:** Feel free to add a new folder with the `.asc` file, a screenshot of the schematic, and a screenshot of the output waveform.
- **Improve explanations:** Help make the theory or comments inside the schematics easier for students to follow.

### Folder Naming Convention
If you add a new circuit, please include:
1. The LTspice schematic file (`.asc`)
2. A clear screenshot of the schematic
3. A screenshot of the resulting waveform

## 📄 License
This project is open source—feel free to use it for learning, studying, or teaching.

