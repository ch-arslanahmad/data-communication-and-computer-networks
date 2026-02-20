As we know, data can be:
- digital
	- discrete
- analog
	- continuous
# Digital-to-Digital Conversion

We can represent digital data via digital signals however for that we need conversion, the conversion involves the following steps:
- Line Coding
- Block Coding
- Scrambling

## Line Coding

Line coding is the process of converting digital data to digital signals.

Digital data is not actually converted into digital signals, rather it is encoded in digital signals.

Even though line coding is called converting of sequence of BITS into digital signal, however, in actuality, it is simply encoding of sequence of bits into the Digital Signal.

Before moving on from line coding, you must know about these characteristics, in that there is,

| Data Element            | Signal Element          |
| ----------------------- | ----------------------- |
| smallest unit of data   | smallest unit of signal |
| what we need to send    | what we can send.       |
| the ones being carried. | the carriers.           |

## Data Rate vs Signal Rate

**Data Rate:** The data rate defines the number of data elements (bits) sent in 1s.
**Signal Rate:** The signal rate is the number of signal elements sent in 1s. The unit is
the baud.

The ratio `r` = number of data elements carried by each signal element.

One goal in data communications
- increase the data rate → increases the speed of transmission
- while decreasing the signal rate → decreases the bandwidth requirement.
**Ideal Case:**

$$
S = N/r
$$
Where, **S** is signal rate whereas
- N is data rate 
- ratio, number of bits carried by single element.
**Practical Case:**
$$
S = c \times N \times (1/r) \hspace{1cm} baud 
$$
**c** is the case which can be, best, average & worst, mostly average.

### Bandwidth

Bandwidth is how much data can pass through a medium, measured in *Hertz*
**Digital:** It’s like the width of a pipe. A fatter pipe (more bandwidth) holds more water (data) at once.
**Analog/Physics Terms:** 
$$
Bandwidth = f_{max} - f_{min}
$$

To note, it is called effective bandwidth.
Theoretically, its infinite,
### Infinite Bandwidth Theory

A perfect digital signal (a square wave) has instantaneous transitions between 0 and 1.
- If switch takes 0 second, then effectively, we can switch $\infty$ in 0 second, send data in only 1 second, effectively infinite bandwidth
#### Perfect Digital Signal
A perfect (theoretical) signal must have only 0 and 1, nothing in between only 1 state. Theoretically the switch must be instant. otherwise value could be recorded between 0 and 1.

```text
   High (1)  ______          ______
            |      |        |      |
   Low (0) _|      |________|      |__
            ^      ^
      Instant Up  Instant Down
```

If we become practical,

```text
   High (1)    ______            ______
              /      \          /      \
   Low (0) __/        \________/        \__
            ^          ^
         Rise Time   Fall Time
```


## Desirable Properties in Line Coding

1. **Self-Synchronization:** the signal has frequent transitions, to keep the clocks of both receiver and sender at sync
2. **Baseline Wandering Immunity**:
A receiver doesn't just look at a single pulse in isolation. To be accurate, it keeps a **running average** of the signal it has seen over time. This average is called the **Baseline**.
- Long lines of 0s or 1s should not cause the receiver voltage to drift from the baseline.
3. **Error Detection & Noise Immunity**: Built-in capability to detect errors.

