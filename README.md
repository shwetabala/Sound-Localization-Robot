# Autonomous Sound Localization Robot

A two-wheeled robot that finds a sound and steers toward it. It compares the loudness at two microphones, one on each side, and curves toward the louder one.

## How It Works

1. **Sample:** a timer reads both microphones at about 10 kHz and collects 1,000 samples from each.
2. **Filter:** a digital high-pass filter (cutoff about 210 Hz) removes the constant offset and slow drift from each signal.
3. **Measure loudness:** each recording is split into 10 parts. The peaks of the parts are averaged so that one noise spike cannot decide the direction.
4. **Choose a direction:** if the two sides are within 0.008 V, the robot goes straight. Otherwise, it turns toward the louder side.
5. **Drive:** the robot moves for 0.3 seconds. To turn, it slows the wheel on the louder side.
6. **Pause:** the motors stop for 0.4 seconds so the next recording does not pick up motor noise.

## Hardware

| Part | Connection |
| --- | --- |
| TI MSP432P401R LaunchPad, 48 MHz | Runs this code |
| Left and right microphone amplifiers | P6.0 and P6.1 (14-bit ADC, channels A14 and A15) |
| Motor speed (PWM) | P2.4 and P2.5 |
| Motor direction | P3.0, P3.5, P3.6, and P3.7 |

## Building the Code

The code was built in TI Code Composer Studio. It also needs these files, which are not included here:

- TI's MSP432 DriverLib
- `SysTick` and `Clock` from the TI Robotics System Learning Kit

## Credits

This was a two-person project at UC Davis COSMOS, Cluster 8, in July 2026. I did the majority of the coding, my teammate did the majority of the circuit board (PCB) work, and we debugged the robot together.

The course provided the starter code: the timer, ADC, and PWM setup, the sample-then-drive structure, and an example of the filter and peak average for one microphone.

We added and tuned:

- Filtering and loudness measurement for the second microphone
- The filter cutoff
- The steering decision and its 0.008 V tolerance
- The motor functions for turning
- The motor speeds and timing
