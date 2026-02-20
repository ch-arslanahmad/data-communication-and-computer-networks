## Line Coding Schemes
Line coding schemes are all ways line coding is done.

We need different schemes because every communication medium (copper wire, fiber, air) has different physical limits. It’s a trade-off between three things:
- **Bandwidth Efficiency:** How much data into the signal? (Multilevel is king here).
- **Synchronization:** Can the receiver "stay in time" without a separate clock wire? (Biphase/Manchester is king here).
- **Noise/Error Resistance:** How easily can the receiver distinguish a "1" from a "0" if there is electrical static?

Generically, we have:
- Unipolar
- Polar
- Bipolar
- Multilevel
- Multi-transition

In a unipolar scheme, all the signal levels are on one side of the time axis, either above
or below.
### Unipolar
#### NRZ (Non-Return-to-Zero)
It's the simplest way to turn data into electricity.

. It uses two voltage levels on the **Amplitude (Vertical)** axis:
- **Bit 1:** A positive voltage (V).
- **Bit 0:** Zero voltage (0).

It is called **Non-Return-to-Zero (NRZ)** because the signal stays at the same level for the **entire duration** of the bit


### Polar Schemes

In polar schemes, the voltages are on both sides of the time axis. 

For example, the voltage level for 0 can be positive and the voltage level for 1 can be negative but with context.

#### NRZ
We have 2 versions of Polar NRZ
- NRZ-I
- NRZ-L

| **Feature**           | **NRZ-L (Level)**                | **NRZ-I (Invert)**                                                           |
| --------------------- | -------------------------------- | ---------------------------------------------------------------------------- |
| **How to read a bit** | You check the **Voltage Level**. | You look for a **Voltage Change**.                                           |
| **Logic for '0'**     | Typically Positive (+) voltage.  | **No Change** in voltage.                                                    |
| **Logic for '1'**     | Typically Negative (-) voltage.  | **Invert/Switch** the voltage.                                               |
| **Main Advantage**    | Extremely simple to build.       | Better at keeping the sender and receiver "synced" when sending a lot of 1s. |
![[polar-nrz.png]]

Here, for
**NRZ-L:** simple positive voltage, 0 and negative is 1.
**NRZ-I:** Start, set by standard like for this , starts with 0.
Now when you flip the signal, it inverts signal, 0 to 1 and vice versa.
so you will get at,

| 0   | 1 (flipped) | 0 (no change) | 0   | 0   | 1 (flip) | 1 (flip) | 1 (flip again) | 0 (no flip) |
| --- | ----------- | ------------- | --- | --- | -------- | -------- | -------------- | ----------- |
### RZ
![[pola-rz.png]]

If, it goes from below (-v) to 0 -> then 0
If, it goes from up (+v) to 0 -> then 1

### Biphase (Manchester)


Categorized:
- **Unipolar (e.g., NRZ):** All signal levels on one side of the time axis. Simple but costly and has DC issues; rarely used.
- **Polar:** Levels on both sides of the axis.
    - **NRZ-L:** Level determines bit value. Suffers from DC and synchronization problems.    
    - **NRZ-I:** _Inversion_ (change) for a 1, no change for a 0. Better than NRZ-L but still has issues with long 0s.
    - **RZ (Return-to-Zero):** Returns to zero mid-bit. Needs more bandwidth; not commonly used.    
    - **Biphase (Manchester):** Combines RZ and NRZ ideas. Always has a transition in the middle of the bit.
    - **Manchester:** Transition from low to high = 1, high to low = 0.
    - **Differential Manchester:** Presence of transition at bit _start_ = 0, no transition = 1. Excellent synchronization, no DC, but requires **double the bandwidth** of NRZ.    
- **Bipolar (Multilevel Binary - e.g., AMI):** Uses three levels (+V, 0, -V). Binary 0 = 0V; Binary 1 alternates between +V and -V. No DC component, but long 0s cause sync loss.
- **Multilevel:** Encodes `m` data bits into `n` signal elements with `L` levels to increase efficiency.
    - **2B1Q:** 2 bits -> 1 quaternary (4-level) signal element. Used in DSL.
    - **8B6T:** 8 bits -> 6 ternary (3-level) signal elements. Used in 100BASE-4T. Includes redundancy for DC balance and error detection.
    - **4D-PAM5:** Used in Gigabit Ethernet over copper. Sends data over 4 wires simultaneously using 5 voltage levels, achieving very high data rates.
- **Multitransition (e.g., MLT-3):** Uses three levels and complex transition rules to shape the signal, reducing the required bandwidth. Used in 100 Mbps LANs over copper.