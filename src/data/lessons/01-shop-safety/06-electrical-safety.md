---
title: "Electrical Safety Around Machine Tools"
module: "01-shop-safety"
lessonNumber: 6
description: "Understand how current injures people, spot electrical hazards around machines, and know what an operator must leave to an electrician."
objectives:
  - "Explain why current, not voltage alone, determines how severe a shock is"
  - "Calculate body current from voltage and resistance for wet and dry skin"
  - "Distinguish the jobs of a fuse, a protective earth, and an RCD or GFCI"
  - "Recognize electrical defects and respond to a shock victim safely"
duration: "30 minutes"
difficulty: "beginner"
tags: ["safety", "electrical", "rcd", "grounding"]
---

## Electricity and Coolant Share a Room

A CNC machine combines a three-phase supply — typically 400 V in Europe, and 208 V or 480 V in North America — with water-based coolant, metal floors, flexing cables, and sharp chips. The machine builder separates them well. Your job is to notice when that separation has failed.

## Current Does the Damage

Voltage pushes, resistance opposes, and the current that results is what injures you. Ohm's law gives the size of it:

```text
Current (A) = Voltage (V) / Resistance (Ω)
```

Body resistance changes enormously with moisture. Commonly quoted values are around 100 000 Ω for dry, unbroken skin and 1 000 Ω for wet skin.

**Worked example — touching a live 230 V conductor:**

| Skin | Calculation | Current |
|---|---|---|
| Dry | 230 / 100 000 | 0.0023 A = 2.3 mA |
| Wet | 230 / 1 000 | 0.23 A = 230 mA |

The voltage is the same and the current is 100 times higher. The approximate effects of a one-second shock from hand to foot are below; published tables differ slightly on the exact limits.

| Current | Typical effect |
|---|---|
| 1 mA | Faint tingle |
| 5 mA | Slight shock, disturbing but not painful |
| 6–30 mA | Painful; muscles may lock so you cannot let go |
| 50–150 mA | Extreme pain, breathing may stop, death possible |
| Above 1 A | Heart stops pumping effectively, severe burns |

:::key-concept
Dry skin turned 230 V into a tingle. Coolant on your hands turned it into a current that can kill. Keep wet hands away from plugs, switches, and damaged cables.
:::

These figures assume low-voltage mains. Higher voltage breaks down skin resistance, so dry hands are never a form of protection.

## What Protects You

These three devices do different jobs, and one does not replace another.

- **Fuse or circuit breaker** — protects the *wiring* from overheating. A 16 A breaker does not trip at 230 mA, so it will not save you from a shock.
- **Protective earth (ground)** — connects metal enclosures to earth. If a live wire touches the cabinet, a large fault current flows and the breaker trips, instead of the cabinet waiting for you to touch it.
- **RCD (Europe) or GFCI (North America)** — compares the current going out with the current coming back, and trips on a small difference. RCDs for personal protection are typically rated at 30 mA; GFCIs for personnel trip at about 5 mA.

:::warning
Never cut off the earth pin or use an adapter that defeats it. The tool still runs, so nothing seems wrong until the day the insulation fails and the metal body becomes live.
:::

Use an RCD- or GFCI-protected outlet for portable tools, particularly near coolant or outdoors. Press its test button at the interval your shop specifies.

## Defects to Look For

Check before you plug in or start up:

- Cracked, cut, or taped-over cable insulation
- Cable outer sheath pulled out of the plug so the inner wires show
- Scorch marks, a warm plug, or a burning smell
- A cabinet door open, unlatched, or with a missing gland or seal
- Coolant dripping onto a junction box, pendant, or limit switch
- A slight tingle when touching the machine

A tingle is never normal. It means the enclosure is carrying a voltage and the earth may be broken. Stop, keep everyone away from the machine, and call an electrician.

## Extension Leads

- Use them for temporary work only, not as permanent wiring.
- **Unroll the reel fully.** A coiled cable under load cannot shed its heat and can melt.
- Check the rated power against the tool. A 10 A lead at 230 V is good for 10 × 230 = 2 300 W.
- Do not plug one extension or power strip into another.
- Route cables away from chips, wheels, and doorways, or cover them.

## The Cabinet Is Off Limits

Only electrically qualified people open a machine's electrical cabinet. As an operator you may:

- Use the main disconnect as you have been trained
- Keep the cabinet closed and its cooling filter clean, if this is on your checklist
- Keep the space in front of it clear — US rules generally call for about 0.9 m or more, depending on voltage and layout

You may not reset a tripped drive by opening the cabinet, or "just look" with a screwdriver. The drive capacitors stay charged after the power is off, as covered in the lockout lesson.

:::pro-tip
If a breaker trips, reset it **once** at most, and only if resetting it is part of your job. If it trips again there is a fault. Repeated resetting feeds energy into that fault until something burns.
:::

## Helping Someone Who Is Being Shocked

1. **Do not touch them.** Their muscles may be locked onto the conductor, and the current will pass into you.
2. **Cut the power** at the disconnect, breaker, or plug.
3. If you cannot, and the supply is ordinary low voltage, push the source away with something dry and non-conducting, such as a dry wooden pole, while standing on something dry. For high voltage, stay well back and call for help.
4. **Call emergency services** — 112 in the EU, 911 in the US.
5. If they are not breathing normally, start CPR and send someone for the defibrillator (AED).

Anyone who has had a significant shock needs medical assessment even if they feel fine. Heart rhythm problems and internal burns do not show on the skin.

## Shop-Floor Task

Check three portable tools or leads near your station against the defect list. Take anything damaged out of use, tag it, and report it. Then find the disconnect for your machine and the nearest AED.

## Self-Check Questions

**1. Calculate the body current for 230 V with a resistance of 1 000 Ω. Will a 16 A breaker trip?**

<details>
<summary>Show Answer</summary>

230 / 1 000 = 0.23 A, or 230 mA. That can kill, but it is far below 16 A, so the breaker will not trip. An RCD or GFCI is designed to detect this kind of leakage.
</details>

**2. What does the protective earth do if a live wire comes loose inside a cabinet?**

<details>
<summary>Show Answer</summary>

It gives the fault a low-resistance path, so a large current flows and trips the breaker. Without it, the metal cabinet stays live until someone touches it.
</details>

**3. You feel a slight tingle when you touch the machine. What do you do?**

<details>
<summary>Show Answer</summary>

Stop using it, keep others away, and call an electrician. A tingle means the enclosure is carrying a voltage, and the protective earth may have failed.
</details>

**4. A colleague is frozen to a live tool. What is your first action?**

<details>
<summary>Show Answer</summary>

Cut the power at the plug, breaker, or disconnect. Do not touch them while they are in contact, because the current would pass through you as well.
</details>
