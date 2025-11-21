
#### Data
Basic unit of information
#### Signal
A **signal** is simply **a piece of information that changes over time**. That’s it.

Data or signals can be analog or digital:
### Analog & Digital Data

|              | Analog Data                                                                                                                                                                                            | Digital Data                                                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Meaning**  | The term analog data refers to information that is continuous.                                                                                                                                         | Digital data refers to information that has discrete states.                                                                                                                                   |
| **Examples** | For example, an analog clock that has hour, minute, and second hands gives information in a continuous form; the movements of the hands are continuous.                                                | On the other hand, a digital clock that reports the hours and the minutes will change suddenly from 8:05 to 8:06.<br>Data can either be 2 or limited values (needs to be countable, separate). |
| **Signals**  | An analog signal has infinitely many levels of intensity over a period of time. As the wave moves from value A to value B, it passes through and includes an infinite number of values along its path. | A digital signal, on the other hand, can have only a limited number of defined<br>values. Although each value can be any number, it is often as simple as 1 and 0.                             |

>[!NOTE]
>A device cannot store analog signals just discrete or fixed points of a analog signals as Analog signals vary continuously over time and can, in theory, take an infinite number of values at every instant, which cannot be calculated.
>However you can store/calculate a part (a periodic signal) analog signal hence why in devices periodic analog signals are used.

## Periodic & Non-Periodic Signals:

Both analog and digital signals can take one of two forms: periodic or nonperiodic
(sometimes referred to as aperiodic; the prefix a in Greek means “non”).

A **periodic signal** completes a pattern within a measurable time frame, called a period, and repeats that pattern over subsequent identical periods. The completion of one full pattern is called a cycle.

A **nonperiodic signal** changes without exhibiting a pattern or cycle that repeats over time.
Both analog and digital signals can be periodic or nonperiodic.
In data communications, we commonly use *periodic analog signals* and *nonperiodic digital signals*.



### Periodic Analog Signals

It can be:
- Simple
- Composite
### 1) Simple periodic analog signal
- A **simple** periodic analog signal = **one sine wave**.
- It has **one frequency**, one amplitude, one phase.
- It **cannot be decomposed** further because a sine wave is the fundamental building block.

## Sine Wave
A sine wave can be represented by three parameters: the peak amplitude, the frequency, and the phase. These three parameters fully describe a sine wave.

**Amplitude**: the absolute max value of a signal proportional to its energy.
**Period and Frequency**: Frequency is the rate of change with respect to time.
- Change in a short span of time means high frequency.
- Change over a long span of time means low frequency
Period is the amount of time to complete one cycle of a signal in seconds, frequency is its inverse proportional, they are coins of the same characteristic.

>[!NOTE]
>Frequency and period are the inverse of each other.

>[!IMPORTANT]
>If a signal does not change at all, its frequency is zero.
If a signal changes instantaneously, its frequency is *infinite*.

**Phase** is the **relative position of a point on a waveform within its cycle compared to a reference**, usually measured in degrees (0°–360°) or radians (0–2π).

$$
\huge x(t) = A * sin(2π f t + φ)
$$
- `A` = amplitude
- `f` = frequency (Hz)
- `t` = time (seconds)
- `φ` = phase offset (radians or degrees)
**Waveform** – The shape of the signal over time (e.g., sine, square, triangle). It shows how the signal’s amplitude changes, simply, _**variation of a signal’s amplitude over time.**_

**Wavelength**: The distance a signal travels in one period.
$$
\huge w = \frac{c}{f}
$$

##### Use of Sine Wave
We can send a single sine wave to carry electric energy from one place to another. For example, the power company sends a single sine wave with a frequency of 60 Hz to distribute electric energy to houses and businesses. As another example, we can use a single sine wave to send an alarm to a security center when a burglar opens a door or window in the house. In the first case, the sine wave is carrying energy; in the second, the sine wave is a signal of danger


##### Time and Frequency Domains
- time-domain: shows changes in signal amplitude with respect to time
- frequency-domain: show the relationship between amplitude (maximal) and frequency.

### 2) Composite periodic analog signal
- A **composite** signal = **multiple sine waves added together**.
- Each sine wave has its own frequency.
- You **can decompose it** into its individual sine components (Fourier series for periodic signals).

If we had only one single sine wave to convey a conversation over the phone, it would make no sense and carry no information. We would just hear a buzz. 

We communicate and understand composite signals, everything that can hear and feel is composite signal.

>[!note]
>A single-frequency sine wave is not useful in data communications;
we need to send a composite signal, a signal made of many simple sine waves

It can also be periodic or non-periodic.
##### Fourier analysis
According to Fourier analysis, any composite signal is a combination of simple sine waves with different frequencies, amplitudes, and phases.
#### Bandwidth
The range of frequencies contained in a composite signal is its bandwidth. The band-
width is normally a difference between two numbers. For example, if a composite signal
contains frequencies between 1000 and 5000, its bandwidth is 5000 − 1000, or 4000.
$$
\huge B= f_{max} - f_{low}
$$


### Digital Signals

#### Bit Rate
Most digital signals are nonperiodic, and thus period and frequency are not appropriate characteristics. Another term—bit rate (instead of frequency)—is used to describe digital signals. The bit rate is the number of bits sent in 1s, expressed in bits per second (bps).


Bit Length
We discussed the concept of the wavelength for an analog signal: the distance one cycle
occupies on the transmission medium. We can define something similar for a digital
signal: the bit length. The bit length is the distance one bit occupies on the transmission medium.
$$
\large {Bit \ length} = {propagation \ speed} \times {bit \ duration}
$$

### Key Terms
analog
analog data

analog signal
attenuation
bandpass channel
bandwidth
baseband transmission
bit length
bit rate
bits per second (bps)
broadband transmission
composite signal
cycle
data
decibel (dB)
digital
digital data
digital signal
distortion
Fourier analysis
frequency
frequency-domain
fundamental frequency
harmonic
Hertz (Hz)
jitter
latency
low-pass channel
noise
nonperiodic signal
Nyquist bit rate
peak amplitude
period
periodic signal
phase
processing delay
propagation speed
propagation time
queuing time
Shannon capacity
signal
signal-to-noise ratio (SNR)
sine wave
throughput
time-domain
transmission time
wavelength
# Glossary
