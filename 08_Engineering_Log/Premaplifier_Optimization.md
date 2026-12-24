
# AGC Engineering Log

## 1. Introduction

This document describes the engineering challenges, design decisions, and modifications made during the development of a wideband Automatic Gain Control (AGC) circuit for receiver applications.

The development process involved theoretical calculations, component selection, LTspice simulations, circuit optimization, and PCB design. Several technical challenges were encountered throughout the project, particularly concerning signal distortion, preamplifier gain, detector selection, feedback behavior, and simulation accuracy.

## 2. Initial Design and Objectives

The main objective of this project was to design an analog AGC circuit capable of maintaining a relatively constant output amplitude while the input signal amplitude varies.

The main design objectives were:

- Wideband signal operation.
- Automatic gain adjustment.
- Adjustable output amplitude.
- Reduced signal distortion.
- Fast response to changes in input amplitude.
- Stable closed-loop operation.
- Development of a four-layer PCB.

The final circuit architecture consists of the following main stages:

- Preamplifier
- AD8336 variable-gain amplifier
- AD8310 logarithmic detector
- Error amplifier and integrator
- Adjustable reference voltage
- Negative feedback loop

## 3. Preamplifier Gain Optimization

### Initial Design

The preamplifier was initially configured with a voltage gain of four, corresponding to approximately 12 dB.

The purpose of the preamplifier was to amplify weak input signals before they entered the variable-gain stage.

### Problem Encountered

During LTspice simulations, distortion was observed at higher input amplitudes and frequencies.

Although the preamplifier performed satisfactorily under certain operating conditions, increasing the input amplitude and frequency placed greater demands on its large-signal performance.

The required slew rate for a sinusoidal signal is expressed as:

$$
SR = 2\pi f V_{peak}
$$

For example, considering a 1 Vpp input signal at 20 MHz and a preamplifier gain of four:

$$
V_{out,peak} = 4 \times 0.5 = 2V
$$

$$
SR = 2\pi \times 20 \times 10^6 \times 2
$$

$$
SR \approx 251.3\ V/\mu s
$$

This calculation illustrates how increasing the preamplifier gain can significantly increase the required slew rate.

### Design Modification

The preamplifier gain was reduced from four to two.

For the same input signal:

$$
V_{out,peak} = 2 \times 0.5 = 1V
$$

$$
SR \approx 125.7\ V/\mu s
$$

The modification reduced the required slew rate by approximately 50%.

### Engineering Conclusion

A higher preamplifier gain is beneficial when processing weak signals. However, excessive gain reduces the available headroom and increases the risk of distortion at higher frequencies and amplitudes.

The final gain selection represents a compromise between signal amplification, bandwidth, noise performance, and large-signal operation.

## 4. Variable-Gain Amplifier Selection

The AD8336 was selected as the variable-gain amplifier because of its wide bandwidth, wide gain-control range, and linear-in-dB gain characteristic.

The component contains three main functional stages:

- Adjustable preamplifier
- Variable attenuator
- Fixed-gain amplifier

The total gain can be expressed in decibels as:

$$
G_{total} = G_{preamp} + G_{attenuator} + G_{fixed}
$$

The variable attenuator adjusts the signal amplitude according to the differential gain-control voltage.

The nominal gain-control sensitivity is approximately 50 dB/V within the specified linear control region.

This characteristic makes the AD8336 suitable for closed-loop AGC applications because the gain can be adjusted smoothly and predictably.

## 5. Detector Selection

### Initial Investigation

Different detector architectures were investigated during the development of the AGC circuit.

These included:

- Envelope detector
- Square-law detector
- Logarithmic detector
- RMS detector

Each detector architecture has different advantages and limitations regarding frequency response, dynamic range, accuracy, and signal characteristics.

### Final Selection

The AD8310 logarithmic detector was selected for the final AGC architecture.

The main reasons for this selection were:

- Wide input dynamic range.
- Wide operating bandwidth.
- Logarithmic amplitude-to-voltage conversion.
- Relatively constant voltage sensitivity per decibel.
- Compatibility with the linear-in-dB gain characteristic of the AD8336.

The nominal detector sensitivity is approximately:

$$
S_{detector} = 24\ mV/dB
$$

For example, a 6 dB increase in the detector input level produces an approximate output voltage change of:

$$
\Delta V_{detector} = 6 \times 24 = 144\ mV
$$

The logarithmic response simplifies the relationship between changes in signal level and the feedback control voltage.

## 6. Feedback Loop Development

The feedback loop was designed to regulate the output signal amplitude automatically.

A portion of the VGA output signal is applied to the logarithmic detector. The detector converts the signal level into a DC voltage, which is compared with an adjustable reference voltage.

The error signal can be represented as:

$$
V_{error} = V_{ref} - V_{detector}
$$

The controller adjusts the VGA gain according to this error.

When the output amplitude increases above the desired level, the feedback loop reduces the amplifier gain.

Similarly, when the output amplitude decreases below the desired level, the feedback loop increases the amplifier gain.

The feedback process continues until the output approaches the selected amplitude.

An important consideration is that when the error approaches zero, the integrator output does not necessarily become zero. The integrator maintains the control voltage required to establish the appropriate VGA gain.

## 7. Adjustable Output Amplitude

The initial design focused on maintaining a fixed output amplitude of approximately 700 mVpp.

However, a fixed output amplitude limits the flexibility of the circuit.

The design was therefore modified to allow the desired output amplitude to be adjusted through a reference voltage.

This modification allows the AGC circuit to accommodate different receiver signal-conditioning requirements without fundamentally changing its architecture.

The adjustable reference also provides a convenient method for investigating closed-loop behavior at different operating points.

## 8. Attack and Release Time

The dynamic response of the AGC circuit is another important design consideration.

Attack time describes how quickly the circuit responds to an increase in input signal amplitude.

Release time describes how quickly the circuit increases its gain following a reduction in input signal amplitude.

A relatively fast attack response is desirable to reduce the duration of excessive output amplitude.

A slower release response can be beneficial in preventing unnecessary gain fluctuations.

However, increasing the response speed excessively can introduce unwanted oscillations, overshoot, or gain modulation.

The feedback network must therefore provide a suitable compromise between response speed, output stability, and signal quality.

Further transient analysis and hardware measurements are required to fully characterize these parameters.

## 9. LTspice Simulation Challenges

Several simulation challenges were encountered during circuit development.

These included:

- DC operating-point convergence problems.
- Newton iteration failures.
- Gmin stepping failures.
- High-frequency signal distortion.
- Unexpected VGA output behavior.
- DC offset investigation.
- Feedback control-voltage adjustment.
- Long simulation times at higher frequencies.

These challenges were investigated by examining individual circuit stages and comparing their behavior with theoretical calculations and component datasheets.

Rather than investigating the entire circuit simultaneously, individual functional blocks were evaluated separately.

This approach helped distinguish between component limitations, circuit configuration problems, feedback behavior, and simulation-related issues.

## 10. Gain Verification

Individual gain calculations were compared with LTspice simulation results to evaluate circuit behavior.

In one simulation, the target voltage gain was approximately 10 dB.

The following values were obtained:

| Parameter | Value |
|---|---:|
| Input amplitude | 19.989 mVpp |
| Output amplitude | 63.046 mVpp |
| Target gain | 10 dB |
| Simulated gain | 9.977 dB |
| Absolute gain error | 0.023 dB |

The voltage gain was calculated using:

$$
G_{dB} = 20\log_{10}\left(\frac{V_{out}}{V_{in}}\right)
$$

The result showed close agreement with the target gain at this particular simulation operating point.

Additional amplitude sweeps, frequency sweeps, and transient simulations are necessary to characterize the complete AGC operating range.

## 11. PCB Development

A four-layer PCB was developed using KiCad to transfer the circuit design from simulation toward physical hardware implementation.

Important PCB design considerations included:

- Component placement.
- Ground-plane continuity.
- Power-supply decoupling.
- High-frequency signal routing.
- Signal return-current paths.
- Separation of sensitive analog circuitry from potential noise sources.
- Feedback signal routing.
- Thermal considerations.
- Accessibility of measurement points.

The PCB design represents an important step toward practical implementation and experimental verification of the AGC circuit.

## 12. Engineering Trade-offs

Throughout the project, several engineering trade-offs were considered.

| Design parameter | Benefit | Limitation |
|---|---|---|
| Higher preamplifier gain | Improved amplification of weak signals | Reduced large-signal headroom |
| Lower preamplifier gain | Reduced slew-rate requirement | Potentially reduced overall noise performance |
| Fast feedback response | Faster output regulation | Possible overshoot or instability |
| Slow feedback response | Smoother gain adjustment | Longer settling time |
| Logarithmic detection | Wide dynamic range | Waveform-dependent measurement accuracy |
| Wide bandwidth | Greater operating-frequency flexibility | Increased noise and layout challenges |
| Four-layer PCB | Improved grounding and routing flexibility | Increased manufacturing complexity |

These trade-offs demonstrate the importance of considering the complete system rather than optimizing individual circuit stages independently.

## 13. Lessons Learned

This project provided practical experience in the following engineering areas:

- Analog circuit design.
- High-frequency amplifier behavior.
- Variable-gain amplifier architecture.
- Logarithmic detector operation.
- Negative feedback systems.
- Slew-rate and bandwidth limitations.
- Large-signal and small-signal analysis.
- Dynamic range and signal distortion.
- LTspice simulation and troubleshooting.
- Component datasheet interpretation.
- PCB schematic capture and layout.
- Engineering calculations and technical documentation.

One of the most important lessons was understanding that theoretical calculations alone are not sufficient to guarantee satisfactory circuit performance.

Component limitations, parasitic effects, signal amplitude, operating frequency, and feedback dynamics must also be considered.

## 14. Future Improvements

Potential improvements and further investigations include:

- Experimental validation of the four-layer PCB.
- Comparison between simulation and hardware measurements.
- Detailed noise performance analysis.
- Total harmonic distortion measurements.
- Input and output impedance characterization.
- Feedback loop stability and phase-margin analysis.
- Attack and release time optimization.
- Temperature-dependent performance evaluation.
- Power-supply sensitivity analysis.
- Further optimization of the operating frequency and input amplitude range.

## 15. Conclusion

The development of the wideband AGC circuit involved several stages of theoretical investigation, simulation, troubleshooting, and design optimization.

The final architecture combines a variable-gain amplifier, logarithmic detector, adjustable reference, and analog feedback controller to regulate signal amplitude automatically.

The project strengthened my understanding of practical analog and RF electronics, particularly the relationship between theoretical circuit behavior and real component limitations.

Further experimental testing will provide a more complete understanding of the circuit performance and its suitability for practical receiver applications.

## Design Tools

- LTspice
- KiCad
- MATLAB / GNU Octave for further signal analysis

## Author

Mahmood Mohammadi

Electronics Engineering

Metropolia University of Applied Sciences, Finland
