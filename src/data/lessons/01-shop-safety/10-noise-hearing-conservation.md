---
title: "Noise and Hearing Conservation"
module: "01-shop-safety"
lessonNumber: 10
description: "Understand decibels, work out a daily noise dose, and reduce noise at the source before relying on earplugs."
objectives:
  - "Explain why a small rise in decibels is a large rise in sound energy"
  - "Compare US and EU noise limits"
  - "Calculate a daily noise dose from several exposures"
  - "Fit foam earplugs so that they actually work"
duration: "30 minutes"
difficulty: "beginner"
tags: ["safety", "noise", "hearing", "decibels"]
---

## Damage You Do Not Notice

Noise destroys the hair cells in the inner ear, and they do not grow back. It is painless and gradual. High frequencies go first, so speech becomes unclear before it becomes quiet, and most people notice only when others complain about the volume of their television.

If your hearing is dull or your ears ring after a shift, the day was too loud. That recovers at first. Eventually it stops recovering.

## Decibels Are Not Ordinary Numbers

The decibel scale is logarithmic. **Every 3 dB doubles the sound energy**, although it sounds only slightly louder.

- Two machines at 88 dB(A) together produce **91 dB(A)**, not 176.
- Going from 85 to 95 dB(A) is **ten times** the energy.

The "A" in dB(A) means the measurement is weighted to match how the human ear responds.

| Source (at the operator, approximate) | Level |
|---|---|
| Normal conversation | 60 dB(A) |
| CNC machine, light cut, door closed | 70–80 dB(A) |
| Heavy milling or a chattering cut | 85–95 dB(A) |
| Air blow gun | 90–100 dB(A) |
| Angle grinder | 95–105 dB(A) |

These are guide values only. Your own shop has to be measured.

:::pro-tip
A quick test: if you have to raise your voice to be understood by someone an arm's length away, the level is probably around 85 dB(A) or more. Put your hearing protection in, then ask for a measurement.
:::

## The Limits

| Rule | Action level | Limit | Exchange rate |
|---|---|---|---|
| OSHA (US law) | 85 dB(A) | 90 dB(A) | 5 dB |
| NIOSH (US recommendation) | — | 85 dB(A) | 3 dB |
| EU Directive 2003/10/EC | 80 lower, 85 upper | 87 dB(A), at the ear with protection | 3 dB |

All are averages over an 8-hour day. The **exchange rate** is how many decibels halve the permitted time.

In the EU, hearing protection must be made available above 80 dB(A), and it must be worn from 85 dB(A). In the US, a hearing conservation program — with monitoring, hearing tests, protectors, and training — starts at 85 dB(A).

:::key-concept
OSHA's limit is a legal minimum, not a safe level. NIOSH and the EU use the 3 dB exchange rate because it follows the actual sound energy. Aim for 85 dB(A) or lower, whatever country you work in.
:::

## Calculating a Daily Dose

Permitted time under the OSHA method, with level L in dB(A):

```text
T = 8 / 2^((L − 90) / 5)   hours
Dose (%) = 100 × (C1/T1 + C2/T2 + ...)
```

C is the actual time at each level.

**Worked example.** One shift contains 2 hours of grinding at 95 dB(A), 4 hours of milling at 90 dB(A), and 2 hours at 85 dB(A).

| Level | Permitted time T | Actual time C | C / T |
|---|---|---|---|
| 95 dB(A) | 4 h | 2 h | 0.500 |
| 90 dB(A) | 8 h | 4 h | 0.500 |
| 85 dB(A) | 16 h | 2 h | 0.125 |
| **Total** | | **8 h** | **1.125 = 112.5 %** |

The hearing conservation program begins at a dose of 50 %, so this shift is well above it. It equals an 8-hour average of about 91 dB(A).

Notice that two hours of grinding contribute as much as four hours of milling. Shortening or quieting the loudest task gives the greatest benefit.

## Reduce Noise at the Source

Earplugs come last. First, work through these:

1. **Stop the chatter.** Shorter tool overhang, a more rigid setup, or a different spindle speed. This gives a better surface finish and longer tool life too.
2. **Keep doors closed** and replace worn door seals.
3. **Use quiet air nozzles**, and fix leaks. A leaking fitting hisses all day.
4. **Maintain machines.** A noisy bearing or belt is also a warning of failure.
5. **Line chutes and bins** where parts drop onto metal.
6. **Separate** the grinder or saw from people who do not need to be next to it.

## Wearing Protection So It Works

Foam plugs give very little protection when fitted badly, and most people fit them badly:

1. **Roll** the plug into a thin, crease-free cylinder with clean fingers.
2. **Reach** over your head with the other hand and pull the ear up and back.
3. **Insert** it quickly, well into the canal.
4. **Hold** it for 20–30 seconds while it expands.

Your own voice should sound deeper and hollow. If most of the plug is visible from the front, it is not in.

With earmuffs, the seal is everything. Safety-glasses arms, long hair, and worn cushions all let noise in.

The rating on the packet — NRR in the US, SNR in Europe — comes from a laboratory. The PPE lesson shows how to reduce an NRR to a realistic figure.

:::warning
Taking protection out for short periods ruins it. If you wear excellent protectors for 7.5 hours of an 8-hour shift and remove them for the other 30 minutes in the noise, your effective reduction cannot exceed about 12 dB, however good the protectors are.
:::

Do not over-protect either. If you cannot hear alarms, a forklift, or a tool starting to fail, you have swapped one hazard for another. Music earbuds are not hearing protection.

## Hearing Tests

Your first test is the **baseline**, and later tests are compared with it. Stay away from loud noise for at least 14 hours beforehand, or temporary dullness makes your baseline look worse than it is. Go to every test: it is the only way to catch a change while you can still act on it.

## Shop-Floor Task

Use a phone sound-meter app to compare levels at five places in your shop, including beside a machine with its door open and closed. A phone is not accurate enough for legal measurement, but it shows clearly which places are worst. Report anything above 85 dB(A).

## Self-Check Questions

**1. Two machines each produce 85 dB(A) at your position. What is the combined level?**

<details>
<summary>Show Answer</summary>

88 dB(A). Two equal sources double the sound energy, which adds 3 dB.
</details>

**2. Using the OSHA formula, how long is permitted at 100 dB(A)?**

<details>
<summary>Show Answer</summary>

T = 8 / 2^((100 − 90)/5) = 8 / 2^2 = 2 hours.
</details>

**3. A worker spends 3 hours at 95 dB(A) and 5 hours at 85 dB(A). What is the OSHA hearing-conservation dose, and is the program required?**

<details>
<summary>Show Answer</summary>

3/4 + 5/16 = 0.75 + 0.3125 = 1.0625, or about 106 %. The program starts at 50 %, so it is required.
</details>

**4. A milling cut starts to chatter loudly. What should you do before reaching for earplugs?**

<details>
<summary>Show Answer</summary>

Remove the cause: reduce tool overhang, improve rigidity, or change the spindle speed. That cuts the noise at its source and improves finish and tool life. Hearing protection is still worn if the level stays high.
</details>
