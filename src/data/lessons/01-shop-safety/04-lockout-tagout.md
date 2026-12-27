---
title: "Lockout/Tagout: Controlling Hazardous Energy"
module: "01-shop-safety"
lessonNumber: 4
description: "Isolate a CNC machine from every energy source, prove it is dead, and return it to service safely."
objectives:
  - "Identify every energy source on a CNC machine, including stored energy"
  - "Carry out the lockout sequence in the correct order"
  - "Explain why an emergency stop is not a lockout"
  - "Decide whether a task needs lockout or counts as normal production"
duration: "35 minutes"
difficulty: "beginner"
tags: ["safety", "loto", "lockout", "maintenance", "energy"]
---

## Why a Switched-Off Machine Can Still Kill

A technician is reaching into a machine to free a jammed chip conveyor. The machine is stopped and the screen is dark. Someone walks up, sees an idle machine, and turns it on.

Lockout exists to make that impossible. It physically blocks the energy supply with a padlock, and the only key is in the pocket of the person at risk. In the United States the governing standard is OSHA 29 CFR 1910.147. In the EU, equipment must be capable of being isolated from its energy sources, and employers set the procedure under national law. The sequence taught in both is nearly identical.

- **Lockout** — a lock holds the isolating device in the off position. It *prevents* operation.
- **Tagout** — a tag warns people not to operate it. It only *asks*.

:::key-concept
A tag is information; a lock is a barrier. If the isolator can take a lock, use a lock.
:::

## An E-Stop Is Not a Lockout

The emergency stop is a control function. It tells the machine to stop, but the electrical cabinet remains live, and anyone can twist the button to release it. The same is true of the door interlock, the key switch on the control, and the power-off button.

Only an **energy-isolating device** counts: the main disconnect switch, a lockable air shut-off valve, a hydraulic isolation valve, or a pulled plug.

## Every Energy Source on a CNC Machine

The main disconnect deals with only the first line of this table.

| Energy | Where it is | How to control it |
|---|---|---|
| Electrical supply | Main disconnect | Switch off and lock |
| Stored electrical | Capacitors in the servo and spindle drives | Wait the discharge time on the drive label, then measure |
| Pneumatic | Air service unit, tool-change cylinders | Close and lock the valve, vent the downstream air |
| Hydraulic | Chuck, tailstock, clamp circuits, accumulators | Isolate, then relieve pressure |
| Gravity | Vertical Z axis, turret, lifting door | Lower to a rest or block mechanically |
| Spring | Drawbar disc springs, spring-applied clamps | Follow the machine builder's procedure |
| Thermal | Spindle, motors, fresh chips | Allow to cool |

:::warning
Gravity does not switch off. A vertical axis is held up by a motor brake or a counterbalance. If you release that brake, or remove the motor or ballscrew, the whole head can drop. Block it before you start, even with the power locked out.
:::

:::warning
A 400 V three-phase supply charges the drive's DC bus to roughly 566 V (400 × 1.414), and the capacitors hold that charge after the disconnect is open. Work inside the electrical cabinet belongs to a qualified electrician.
:::

## The Lockout Sequence

The order matters. Each step protects you during the next one.

1. **Prepare.** Identify every energy type, how large it is, and which device isolates it. Use the written procedure for that specific machine.
2. **Notify** the operators and anyone else affected.
3. **Shut down** using the normal stopping procedure.
4. **Isolate.** Operate every isolating device: electrical, air, hydraulic.
5. **Lock and tag.** Your own lock, your name, the date, and the reason.
6. **Release stored energy.** Vent, bleed, discharge, lower, or block.
7. **Verify.** Check that nobody is exposed, then try to start the machine. It must stay dead. Return the controls to off afterwards.

Step 7 is the one people skip, and it is the only step that shows the others worked. A mislabelled disconnect is discovered here — or by your hand.

:::pro-tip
When checking for voltage, qualified people use live–dead–live: test the meter on a known live source, test the circuit, then test the meter on the live source again. That proves the zero reading came from the circuit and not from a broken meter.
:::

## Returning to Service

1. Remove tools, rags, and loose parts, and refit every guard.
2. Check that everyone is clear.
3. Each person removes **their own** lock.
4. Tell the affected operators the locks are off.
5. Restore energy and test.

Nobody removes another person's lock. If someone has gone home with their lock still fitted, the employer must follow a specific documented procedure — not a pair of bolt cutters.

## More Than One Person

When a team works on one machine, everyone at risk needs protection equal to a personal lock. The usual way is a **hasp**, which accepts several padlocks, or a **lock box** that holds the isolation keys while each worker locks the box. The machine cannot restart until the last lock comes off.

## Who Is Allowed to Do This

- **Authorized employee** — trained to lock out and to do the service work.
- **Affected employee** — operates the machine, or works nearby. Must recognize a lockout and leave it alone.

As a new operator you are normally an *affected* employee. You do not apply lockout until you are trained and authorized for that machine.

## When Is Lockout Required?

Lockout covers **servicing and maintenance**. OSHA exempts minor tool changes and adjustments during normal production, but only if they are routine, repetitive, and integral to production, *and* another measure gives effective protection.

| Task | Lockout? |
|---|---|
| Changing an insert with the machine stopped in setup mode, following shop procedure | Usually no — minor tool change |
| Loading a part with the door interlock working | No — normal production |
| Clearing a jammed chip conveyor by hand | Yes |
| Replacing a coolant pump, belt, or way cover | Yes |
| Bypassing an interlock or removing a guard to reach in | Yes |

If you are unsure, lock it out. The cost is ten minutes.

## Shop-Floor Task

Stand at one machine and find its main disconnect, its air shut-off, and its written lockout procedure. List every stored energy source you can identify. Do not operate anything. Compare your list with the procedure.

## Self-Check Questions

**1. Why is pressing the emergency stop not enough before reaching into a chip conveyor?**

<details>
<summary>Show Answer</summary>

The E-stop is a control function. The supply remains connected and anyone can reset the button. Only a locked energy-isolating device, such as the main disconnect, prevents a restart.
</details>

**2. The main disconnect is locked off. Name three hazards that may still be present.**

<details>
<summary>Show Answer</summary>

Any three of: charge in the drive capacitors, compressed air, hydraulic pressure or accumulators, a vertical axis held up against gravity, spring force in the drawbar, and hot components.
</details>

**3. What does the verification step prove, and how is it done?**

<details>
<summary>Show Answer</summary>

It proves the isolation worked. After making sure nobody is exposed, you try to start the machine with its normal controls and confirm it stays dead, then return the controls to off. For electrical work, a qualified person also tests for absence of voltage.
</details>

**4. A colleague has left for the day with their lock still on the machine. Can you cut it off?**

<details>
<summary>Show Answer</summary>

No. Only the person who applied a lock removes it. If they are unavailable, the employer must follow a specific documented removal procedure.
</details>
