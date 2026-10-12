**Author: Sinclair Lab.** Updated 12 October 2026. The three-controller comparison is documented in the report dated 28 August 2026; the software upgrade and Gen2 Pro tests followed that comparison.

We compared **Moku:Go, QNimble Quarto, and a first-generation Red Pitaya STEMlab 125-14** to choose a controller for laser-intensity stabilization. Red Pitaya gave the fastest response, the widest measured feedback bandwidth, and the strongest low-frequency disturbance suppression. It also had the lowest cost per usable loop. Although its in-loop photodetector noise was higher, we chose Red Pitaya as the best fit for our application because speed, disturbance rejection, and cost were the priorities.

We then wanted to use the same control system on a **Gen2 Pro Red Pitaya running the newer Red Pitaya OS2**. To do this, we upgraded [Wanlin's modified PyRPL code](https://github.com/wwlyn/pyrpl_change): we updated the Python environment, added the OS2 FPGA-loading procedure, and built an FPGA image for the Gen2 Pro's Z7020 chip while preserving Wanlin's control logic. Finally, we tested the upgraded system in an electrical self-loop, compared its noise with Gen1, and measured the oscillation produced at high integral gain.

## 1. Comparing the three controllers

### What we tested

The comparison used Moku:Go, QNimble Quarto, and a **Gen1 STEMlab 125-14 running Red Pitaya OS 1.04-18 and Python 3.9**. The Red Pitaya ran Wanlin's `max_hold_no_iir_improvement` PyRPL/FPGA code with the Python 3.9 compatibility update.

For the laser test, each controller adjusted the analog input of an acousto-optic modulator (AOM) driver. The AOM changed the laser intensity, and a photodetector measured that intensity and returned the feedback signal. The controller acted to keep the detector voltage at the chosen setpoint. We also ran two electrical tests without the optical system: an I-only step-response test with the output fed back to the input, and a P-only open-loop frequency-response test with no feedback connection.

The optical setup used a 780 nm laser, a Gooch & Housego 3100-126 AOM, a G&H 1100ADP-AD-1.5 driver, a PDA8A2 photodetector, and a 0.1 neutral-density filter. Moku and Red Pitaya used the same **double-pass AOM path**; QNimble used a **single-pass path** with the same component models. A 1.0 V driver-control signal produced approximately 1.7 V DC at the detector in both paths. The different optical paths must be considered when comparing QNimble with the other two systems.

### How the controllers were configured

Each controller compared the measured voltage with a target voltage, called the **setpoint**, and adjusted its output to reduce the difference. **LOCK** enabled feedback correction; **HOLD** paused it. The implementations used in the comparison are described separately below.

#### Moku:Go

- **Control implementation:** We used Moku's stock PID Controller. A custom GenInst module routed the measurement and setpoint signals into it.
- **Inputs and output:** Physical Input 1 carried the measured signal. The setpoint was Physical Input 2 plus the offset entered in Control0. With Input 2 at zero, Control0 provided a manual setpoint. The PID drove Physical Output 1.
- **HOLD behavior:** GenInst sent the same measured sample to both PID inputs. This made the error zero and stopped the integral term from accumulating further correction.

#### QNimble Quarto

- **Control implementation:** We wrote firmware for two independent PID loops and a Python interface for configuring them. Each loop updated every 4 µs, or 250,000 times per second.
- **Inputs and outputs:** Loop 1 used Input 1 for the measurement, Input 2 for the external setpoint, and Output 1 for the correction. Loop 2 used Inputs 3 and 4 and Output 2 in the same way. Each loop could also use a manual setpoint entered through the Python interface.
- **HOLD behavior:** The firmware froze the current P, I, and D contributions, keeping the output voltage fixed until feedback resumed.

#### Red Pitaya Gen1

- **Control implementation:** We used Wanlin's FPGA-based PI controller, operated through PyRPL and a Jupyter notebook. This was the Gen1 system used in the comparison; the Gen2 Pro upgrade is described in Section 3.
- **Inputs and output:** The electrical self-loop tests used Input 1 for the measurement, Input 2 for the reference, and Output 1 for the correction. Wanlin's code also supported external and triggered setpoint operation.
- **HOLD behavior:** Lock/hold control was provided by Wanlin's FPGA logic. We retained that implementation in the Python compatibility update.
- **Calibration:** Before taking measurements, we used the notebook to correct the board's voltage gain and zero offset.

### How quickly did each controller respond?

#### Electrical self-loop: I-only step response

In the **I-only step test**, Output 1 was connected to Input 1, and Input 1 was controlled to follow the reference on Input 2. A waveform generator supplied a 1 kHz square wave switching between 0 and 200 mV. Only the integral term was enabled.

We measured two quantities: the **response delay**, from the reference reaching 10% of its step to the response reaching 10%, and the **rise time**, for the response to move from 10% to 90%.

| I-only electrical self-loop measurement | Moku | QNimble | Red Pitaya Gen1 |
| --- | ---: | ---: | ---: |
| Response delay | 27.77 µs | 5.89 µs | **0.236 µs** |
| 10–90% rise time | 10.08 µs | 12.26 µs | **0.385 µs** |

![I-only electrical step responses](https://github.com/user-attachments/assets/43c186aa-d917-409f-9c8f-b3063e8f93c4)

*Red Pitaya started responding sooner and completed the transition faster than either other controller. Source records: `moku.csv`, `qnr.csv`, and `redpitaya.csv`.*

The Moku result was almost unchanged when we compared our custom lock/hold configuration with the standalone PID: delays were 27.768 and 27.878 µs, and rise times were 10.075 and 10.150 µs, respectively.

#### Open-loop test: P-only frequency response

To measure how quickly each lockbox processed an input signal, we measured its **P-only open-loop frequency response**. A network analyzer applied a swept-frequency signal to the lockbox input and measured the output. The lockbox output was **not connected back to its input**. Only the proportional term was enabled; the integral and derivative terms were disabled.

The change in output amplitude and phase with frequency characterized the lockbox's own input-to-output response. Each trace was referenced to its low-frequency gain and phase, so the phase-lag measurement excluded any fixed signal inversion.

| P-only open-loop measurement | Moku | QNimble | Red Pitaya Gen1 |
| --- | ---: | ---: | ---: |
| Frequency at 90° of additional phase lag | 72.5 kHz | 35.2 kHz | **1.355–1.358 MHz** |
| Frequency where magnitude falls by 3 dB | >764 kHz | 93.8 kHz | >2.0 MHz |

![P-only controller frequency responses](https://github.com/user-attachments/assets/23770644-7fe8-473d-9bff-386593935a3b)

*Red Pitaya was tested at P = −0.5, −0.2, and +1. The three 90° phase-lag frequencies span only 0.19%. A `>` value means the threshold was not reached before the recorded sweep ended.*

### How well did each controller suppress laser-intensity disturbances?

We injected a swept disturbance into the AOM feedback system and measured the resulting in-loop photodetector response. A lower response in decibels means stronger disturbance rejection. We defined the **correction bandwidth** as the first upward crossing of −3 dB above 1 kHz: the point where suppression weakens to that level as the disturbance frequency increases.

A separate Gen2 Red Pitaya running official software served as the network analyzer. The Red Pitaya being evaluated as the feedback controller was the **Gen1** unit.

![Connections for the closed-loop, plant, and servo measurements](https://github.com/user-attachments/assets/b99c1f03-d3e1-4e0e-871a-b8562fe1c083)

*The analyzer measures Input 2/Input 1. The three diagrams show the connections used to measure the closed loop, the optical system, and the controller separately.*

For the closed-loop, plant, and servo sweeps, the detector setpoint was 0.5 V and the analyzer amplitude was 0.1 V. We increased the magnitude of I until oscillation appeared, then reduced it until the system was stable. We repeated this procedure for P. The resulting settings were:

| Controller | P setting | I setting |
| --- | ---: | ---: |
| Moku | −2 dB | 31.25 kHz, instrument setting |
| QNimble | 0.2 | 150,000 s⁻¹ |
| Red Pitaya Gen1 | −0.3 | −210,000 s⁻¹, report convention |

These gain values use each platform's own convention. They apply to these frequency sweeps, not the separate I-only step or P-only response tests.

| Optical feedback measurement | Moku | QNimble | Red Pitaya Gen1 |
| --- | ---: | ---: | ---: |
| Correction bandwidth: upward −3 dB crossing | 80.4 kHz | 31.1 kHz | **331.9 kHz** |
| Closed-loop response at 1 kHz | −34.1 dB | −37.4 dB | **−57.4 dB** |
| Closed-loop response at 10 kHz | −15.5 dB | −17.4 dB | **−37.9 dB** |
| Reported +3 dB servo-bump frequency | 101.1 kHz | 37.4 kHz | 395.8 kHz |

![Closed-loop disturbance rejection through the AOM system](https://github.com/user-attachments/assets/e16b05a7-3d12-41ba-9016-0edafb31f379)

Red Pitaya had the strongest measured suppression at both 1 and 10 kHz. Its correction bandwidth was 4.13 times Moku's and 10.68 times QNimble's. The servo bump describes the rise in response near the high-frequency end of the feedback loop; its reported +3 dB frequency is a different quantity from the −3 dB correction bandwidth.

### What was the noise tradeoff?

We measured the DC detector voltage and its AC-coupled RMS fluctuations while the laser-intensity loop was operating. The DC voltage represented the signal, and the RMS fluctuations represented the noise. We calculated the signal-to-noise ratio (SNR) as `20 log10(DC voltage / AC RMS voltage)`. Higher SNR means smaller fluctuations relative to the signal.

| Detector setpoint | Moku SNR | QNimble SNR | Red Pitaya Gen1 SNR |
| --- | ---: | ---: | ---: |
| 100 mV | 26.1 dB | 25.7 dB | 20.6 dB |
| 300 mV | 34.9 dB | 35.0 dB | 28.6 dB |
| 500 mV | 38.4 dB | 38.8 dB | 31.8 dB |
| 700 mV | 40.7 dB | 41.7 dB | 33.5 dB |
| 900 mV | 42.2 dB | 43.6 dB | 34.9 dB |
| 1000 mV | — | — | 35.3 dB |
| 1100 mV | 43.4 dB | 45.4 dB | — |
| 1300 mV | 44.6 dB | 46.8 dB | — |
| 1500 mV | 46.4 dB | 47.8 dB | — |

At the 500 mV setpoint, for example, Moku measured 508 mV DC with 6.10 mV RMS noise, QNimble measured 494 mV DC with 5.68 mV RMS noise, and Red Pitaya measured 501 mV DC with 12.90 mV RMS noise.

At every shared setpoint from 100 to 900 mV, Red Pitaya had more noise relative to the detector signal: its SNR was 5.5–7.3 dB below Moku and 5.1–8.7 dB below QNimble. These readings came from the detector used by the feedback loop. An independent detector outside the loop would be needed to compare out-of-loop laser stability.

### Hardware and cost

| Attribute | Moku:Go | QNimble Quarto | Red Pitaya Gen1 STEMlab 125-14 |
| --- | --- | --- | --- |
| ADC resolution | 12 bit | 16 bit | 14 bit |
| Sampling rate | 125 MSa/s | 1 MSa/s shared across enabled channels | 125 MSa/s on RF channels |
| Example input voltage step | 2.44 mV at ±5 V | 38.1 µV at ±1.25 V; 152.6 µV at the tested ±5 V range | 122.1 µV at ±1 V |
| Input ranges | ±5 V; ±25 V with attenuation | Selectable ±1.25, ±2.5, ±5, or ±10 V | ±1 V low-voltage range or ±20 V high-voltage range; tests used ±1 V |
| Hardware output range | ±5 V | ±10 V | ±1 V RF output |
| Output limits used in the tests | 0–5 V | 0–2 V | ±1 V |
| Simultaneous external loops in our configuration | 1 | 2 | 1 |
| Interface | Commercial GUI plus custom GenInst | Our Python GUI and firmware | PyRPL and notebook |
| Unit cost in the August 2026 comparison | $799 including PID license | Approximately $2,000 | $489.70 starter kit |
| Cost per usable loop | $799 | Approximately $1,000 | $489.70 |

Each loop in this comparison used two inputs: one for the measurement and one for the reference. The loop counts therefore describe our configuration. QNimble's price was based on purchase history; the other prices were the report's list/distributor prices. All exclude tax, shipping, and accessories.

The Red Pitaya resolution above follows the report's detailed hardware table; the headline table's 12-bit entry was inconsistent with the 14-bit ADC and the stated voltage step. Its ±20 V range applies to the **input**; the Gen1 RF output range is ±1 V.

## 2. Why we chose Red Pitaya

For our laser-intensity-stabilization system, Red Pitaya offered the best combination of **response speed, correction bandwidth, disturbance suppression, and cost**. Its 0.385 µs electrical rise time and 331.9 kHz optical correction bandwidth were substantially better than the other two controllers in these tests. We accepted the higher measured in-loop noise as the tradeoff for those advantages.

Moku and QNimble still have useful strengths. Moku provides a convenient interface, a wider input range, and a double-integrator option. QNimble provides finer voltage steps and two independent loops in one unit. All three configured systems were reported to operate stably over several days. The report also notes that reconnecting Moku's magnetic power lead did not automatically restore its running configuration.

Having selected Red Pitaya, our next step was to make Wanlin's control code work with the **Gen2 Pro hardware and newer Red Pitaya OS2**, and to update the Python environment used to operate it.

## 3. Upgrading Wanlin's code for Gen2 Pro and OS2

The upgrade involved three separate parts: the Python software on the computer, the operating system on the Red Pitaya, and the FPGA design for the Gen2 Pro chip. Throughout this work, we aimed to preserve Wanlin's PI, lock/hold, and triggered-setpoint behavior.

### Updating the Python environment

The controller comparison had used our Python 3.9 compatibility update. That earlier work made installation portable through pip/Conda, selected compatible dependency versions, replaced `netifaces` with the Windows-compatible `netifaces2`, and fixed acquisition-state and GUI compatibility issues.

We then updated the project to **Python 3.14.x** and newer compatible versions of its dependencies. This required replacing removed NumPy and SciPy functions, adapting values passed to stricter Qt GUI interfaces, and replacing the old Quamash event-loop integration with `qasync`. Scripts and Jupyter notebooks now handle their event loops separately so that the GUI can run without replacing a notebook's active loop.

We also moved the package and dependency settings into `pyproject.toml`, added `uv.lock` to record resolved dependencies, and adopted `uv` for installation and execution. Compatibility tests cover the Python code, GUI/event-loop behavior, and a real Jupyter kernel. See the [Python 3.9 checkpoint][python39], [Python 3.14 changes][python314], and [packaging changes][uv].

### Loading the FPGA under Red Pitaya OS2

Wanlin's original setup loaded its FPGA image through the legacy `/dev/xdevcfg` interface. OS2 uses **FPGA Manager** and a **device-tree overlay**, a file that tells the operating system how to connect to the loaded FPGA design.

We added an OS2 loader that identifies the board and installed OS, chooses the correct FPGA image and overlay, and checks that the load succeeded. It supports the two observed OS2 firmware filenames, `fpga.bit.bin` and `fpga.bin`, with a matching overlay for each. These overlays were derived for Wanlin's design, including its clocks, interfaces, and direct XADC connection.

Testing on the board revealed problems with SSH command completion and hardware-profile detection. We fixed these by using non-interactive SSH probes and parsing the official profile information. The notebook now separates board identification, FPGA programming, and connection to PyRPL so each step can be checked independently.

The loader supports OS2 release 2.07 or later when the installed loading script matches a supported format. It checks file hashes, board identity, FPGA Manager status, and PyRPL register information. The recorded field tests used OS 2.07-3. Early OS2 releases, OS3, and unknown board/loading configurations remain unsupported. [OS2 implementation record][os2]

### Building for the Gen2 Pro Z7020

The Gen1 controller used a **Zynq-7010**, while our Gen2 Pro uses a **Zynq-7020**. The Pro therefore needed a separately built FPGA image for the correct chip.

We created a Vivado 2023.2 build target for the Z7020 and adapted the processor-to-FPGA connections while retaining the control logic, register addresses, clocks, and direct XADC design. The resulting image is named `red_pitaya_z20_gen2_author.bit.bin`. The loader selects it only for the supported Pro configuration: profile 22, `z20_125_v2`, and Z7020.

This image retains all 38 FPGA logic (RTL) source files from Wanlin's checkpoint `387faf3`. Separate PID/filter source repairs were developed on other branches; they are not included in the `gen2pro-os2/main` version used for these tests. [Z7020 build record][z7020]

Gen2 output voltage also depends on the connected load: its documented full scale is ±2 V into high impedance and ±1 V into 50 Ω. We kept the software's voltage normalization unchanged, since software cannot determine the external load. Each board therefore needs voltage gain and offset calibration for the actual channel, cabling, and termination.

### Which versions were tested?

| Hardware and OS | Branch and test status |
| --- | --- |
| Gen1 Z7010 / OS1 | `gen1-os1/main`: accepted after device testing. |
| Gen1 Z7010 / OS2 | `gen1-os2/main`: accepted after device testing; loading, connection, DC/triangle signals, and negative-I PID operation were recorded. |
| Standard Gen2 Z7010 / OS2 | Software support was prepared on `gen2-os2/feature/device-upgrade`, but this board was unavailable for physical testing. No accepted `gen2-os2/main` exists. |
| Gen2 Pro Z7020 / OS2 | `gen2pro-os2/main`: accepted after device testing and used for the noise and oscillation measurements in Section 4. |

The first saved Gen2 Pro result, dated 15 September 2026, confirms successful FPGA loading, PyRPL connection, and PID register reads on the Z7020 Pro with OS 2.07-3. The Gen1/OS1, Gen1/OS2, and Gen2 Pro/OS2 versions were accepted on 24 September following device tests. The standard Gen2 Z7010 remained untested. [First Pro test record][pro-field] · [Acceptance record][acceptance] · [Standard Gen2 preparation][gen2]

Software tests also checked installation, packaging, loader behavior, and source/image identity. The Pro build still has unresolved static-timing findings and an original-source simulation compilation failure. These remain separate engineering issues: successful bench tests demonstrate operation in the tested setup, but do not establish that every FPGA path meets its timing requirement under all operating conditions.

## 4. Testing the upgraded Gen2 Pro

We tested the **Z7020 Gen2 Pro using `gen2pro-os2/main`**. These were electrical self-loop tests, with the controller output fed back to its input. They checked the upgraded controller without the AOM and optical path used in the earlier laser measurements.

### Noise at the working integral-gain setting

With only the integral term enabled, we used **`I = -150000`**. The bench notes record approximately **2.5 mV peak-to-peak** and **600 µV RMS** for Gen2 Pro. Peak-to-peak voltage is the difference between the highest and lowest recorded values; RMS (root-mean-square) describes the overall fluctuation level.

![Electrical self-loop noise for Gen2 Pro, Gen1, and the baseline](https://github.com/user-attachments/assets/a990f04b-073b-4b97-89af-7388d7166d89)

*`NewFile5.png`: yellow / CH1 is Gen2 Pro, purple / CH3 is Gen1, and blue-cyan / CH2 is the baseline. The traces are vertically separated for visibility.*

| Trace | Peak-to-peak voltage shown in the capture | RMS voltage shown in the capture |
| --- | ---: | ---: |
| Gen2 Pro, yellow / CH1 | 2.48 mV | 555 µV |
| Gen1, purple / CH3 | 4.00 mV | 746 µV |
| Baseline, blue-cyan / CH2 | Not displayed | 363 µV |

The capture gives exact readings for that acquisition; the 2.5 mV and 600 µV values are the approximate bench notes. The displayed scales are 2.00 mV/div for all three channels and 2.00 µs/div, with a 250 MSa/s acquisition rate and 6.00 kpoints.

In this capture, Gen2 Pro had approximately **38% lower peak-to-peak voltage and 26% lower RMS voltage** than Gen1. Both RMS readings were above the baseline. No baseline subtraction was applied. This result shows lower measured electrical self-loop noise for Gen2 Pro in this comparison; a matched optical experiment is still needed to determine its laser-intensity noise.

### Oscillation at higher integral gain

When we increased the integral-gain magnitude to **`I = -1320000`**, the self-loop oscillated near **1.3 MHz** with the spectrum analyzer connected. The initial bench note estimated 1.27 MHz; the analyzer marker in the saved capture reads **1.2933 MHz**.

![Gen2 Pro oscillation near 1.3 MHz](https://github.com/user-attachments/assets/758c2e26-83ec-4792-8dc0-f31e0a632298)

*Spectrum-analyzer capture supplied as `caa.bmp`, converted losslessly to PNG. The displayed timestamp is 1 October 2026 at 04:43:02; no timezone is shown.*

| Analyzer setting or reading | Value |
| --- | ---: |
| Peak marker frequency | **1.2933 MHz** |
| Peak marker amplitude | −9.03 dBm |
| Frequency sweep | 0–2.0000 MHz |
| Resolution bandwidth | 30.000 kHz |
| Video bandwidth | 30.000 kHz |
| Input attenuation | 10 dB |
| Reference level | 0.00 dBm |
| Sweep time | 1.000 ms |

This measurement identifies the oscillation frequency at the stated gain and load condition. It does not measure the usable correction bandwidth. In particular, it is a different experiment from the Gen1 optical-loop bandwidth of 331.9 kHz and the Gen1 P-only 90° phase-lag frequency near 1.355 MHz.

The recorded branch is known, but the exact tested commit, complete cabling, coupling, termination, and bandwidth-limit settings were not recorded with these captures. Those details should accompany a repeat measurement.

## 5. Outcome and next measurements

The three-controller comparison led us to select **Red Pitaya for our laser-intensity-stabilization system**. We then adapted Wanlin's code to Python 3.14, Red Pitaya OS2, and the Gen2 Pro Z7020 hardware. Device tests confirmed operation of the upgraded version, and the later self-loop measurements showed lower electrical noise than the Gen1 capture and oscillation near 1.3 MHz at high integral gain.

The next step is to measure the upgraded Gen2 Pro in the same optical feedback setup used for Gen1. This will establish how the electrical results translate into laser-intensity suppression, bandwidth, and noise. Further measurements should include repeated noise captures with matched instrument settings, an independent out-of-loop detector, loop gain and phase, and lock/hold and triggered-setpoint timing.

To reproduce the Pro tests, use [gen2pro-os2/main](https://github.com/SinclairQuantumLab/pyrpl-wwlyn/tree/gen2pro-os2/main), install its environment with `uv sync --extra test`, and select that environment's Python 3.14 notebook kernel. Use the branch's notebook and its explicitly selected Z7020 image. Keep existing notebook settings/results, and record the tested commit, OS, image hashes, calibration, wiring, gain settings, and load impedance. [Setup instructions][setup]

## Appendix: Separate measurements of the optical system and controller

These measurements help explain the Gen1 comparison. The **plant**, `G_plant`, is the AOM driver, AOM, optics, and photodetector. The **servo**, `G_servo`, is the controller's response from its error input to its output. Their product gives the derived **open-loop response**, `G_open = G_plant × G_servo`.

### Optical-system response

![Measured optical plant responses](https://github.com/user-attachments/assets/35e6b9e4-89a0-4271-8577-5bb68f5c5a48)

Moku and Red Pitaya measured the same double-pass optical system; their plant magnitudes differed by 0.50 dB RMS over 1–100 kHz. QNimble's single-pass plant was approximately 4–5 dB lower. The approximately 180° offset between the recorded Moku and Red Pitaya phases came from their polarity/reference conventions.

### Controller response

![Measured controller responses](https://github.com/user-attachments/assets/64e6cd54-5168-48a4-9bd9-7393c6155632)

| Servo gain | Moku | QNimble | Red Pitaya Gen1 |
| --- | ---: | ---: | ---: |
| At 1 kHz | 23.6 dB | 31.1 dB | 46.5 dB |
| At 10 kHz | 4.2 dB | 11.2 dB | 26.5 dB |

Red Pitaya produced the largest correction per unit error at these frequencies. QNimble's servo phase is shown only through 120 kHz because its higher-frequency phase record was unreliable.

### Calculated open-loop response

![Open-loop responses calculated from plant and servo measurements](https://github.com/user-attachments/assets/b077aa4f-cf2a-4677-8a06-03e00a9a5e8a)

| Derived open-loop quantity | Moku | QNimble | Red Pitaya Gen1 |
| --- | ---: | ---: | ---: |
| Gain at 1 kHz | 34.4 dB | 37.7 dB | 57.3 dB |
| Downward 0 dB crossing | >1 MHz | 83.7 kHz | >1 MHz |

The downward 0 dB crossing is where the calculated loop-gain magnitude falls to one. Moku and Red Pitaya remained above this level at the 1 MHz end of their plant records, so their crossing frequencies are only lower bounds. Red Pitaya's servo sweep extended to 3 MHz, but the shorter plant sweep limited the product to 1 MHz. These calculated crossings use a different definition and measurement from the upward −3 dB disturbance-response bandwidth in Section 1.

### Data and processing

The comparison figures and values come from the report dated 28 August 2026. Step-response traces were normalized to their starting/final levels and smoothed with a seven-sample median followed by a three-sample mean. The Moku and QNimble records used 50 ns sample intervals; Red Pitaya used 1 ns. The natural-response and plant plots used a five-point median followed by a three-point mean. To calculate the open-loop response, servo data were interpolated onto the measured plant frequencies without extrapolation.

Key source records are `moku.csv`, `qnr.csv`, and `redpitaya.csv` for step response; `moku_nrt.csv`, `qnimble_nrt.csv`, and the three `rp_nrt_*.csv` records for P-only response; `moku_cl_1m.csv`, `qnimble cl 200k.csv`, and `rp_cl.csv` for optical disturbance rejection; and the plant/servo CSVs, including `rp_servo_3M.csv`, for the derived open-loop response. Detector SNR values came from bench notes. The Gen2 Pro results in Section 4 came from the later bench notes, `NewFile5.png`, and `caa.bmp`.

[python39]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/commit/407a9d1b8c70f74e6d59a67365d1eaa1d34a0553
[python314]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/.agents/python-3.14-upgrade-changelog.md
[uv]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/.agents/uv-project-migration-changelog.md
[os2]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/.agents/red-pitaya-os2-upgrade-changelog.md
[z7020]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/.agents/z7020-author-baseline-test.md
[pro-field]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/.agents/z7020-author-baseline-field-result.md
[acceptance]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/.agents/pre-repair-main-acceptance-20260924.md
[gen2]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/612dc119fdf5bc96354a3ac6f7de1cf8f28049cb/.agents/red-pitaya-gen2-upgrade-changelog.md
[setup]: https://github.com/SinclairQuantumLab/pyrpl-wwlyn/blob/ea3fc8260e9413e2eeb47314d2a7f17e42460b0c/README.md
