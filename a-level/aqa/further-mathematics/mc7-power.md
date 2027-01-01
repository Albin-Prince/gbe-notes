**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC7.

## What you need to know

Power tells you how fast energy is transferred. An engine that delivers the same energy in half the time has twice the power. This note teaches power from zero and how to use it in vehicle and machine problems.

**Analogy:** two people move the same pile of bricks up to a loft. Both do the same work, but the person who finishes in half the time has twice the power.

### 1. Power as the rate of doing work

$$P = \frac{dW}{dt} \qquad \text{or for a constant rate} \qquad P = \frac{W}{t}$$

- $P$ = power, in watts (W); 1 W = 1 J s$^{-1}$
- $W$ = work done or energy transferred, in joules (J)
- $t$ = time taken, in seconds (s)

Average power is total work divided by total time. Instantaneous power is the rate at a particular moment. Larger units: 1 kW = 1000 W, 1 MW = $10^6$ W.

### 2. Power and speed: $P = Fv$

For a force $F$ moving a body at speed $v$ in the direction of the force:

$$P = Fv$$

Derivation: in a small time $\delta t$ the body moves $v\,\delta t$, so the work is $Fv\,\delta t$; dividing by $\delta t$ gives $P = Fv$.

- $F$ = driving force in the direction of motion, in N
- $v$ = speed, in m s$^{-1}$
- $P$ = useful power, in W

If the force is at an angle $\theta$ to the motion, use the component along the motion: $P = Fv\cos\theta$.

### 3. Vehicles: driving force and resistance

A car on a level road has resistance $R$ opposing motion (friction, air drag). With driving force $F$:

- Resultant force $= F - R = ma$ (Newton's second law).
- At constant speed, $a = 0$, so $F = R$ and the power is $P = Rv$.
- Maximum speed at a given power occurs when $F = R$ again: $v_{\max} = \frac{P}{R}$.

On a slope of angle $\theta$ to the horizontal, the component of weight down the slope is $mg\sin\theta$, so the driving force needed at constant speed is

$$F = R + mg\sin\theta$$

and the power is $P = \left(R + mg\sin\theta\right)v$.

### 4. Lifting and pumping

When a machine lifts a mass at a steady speed, the work is done against gravity: $W = mgh$, so

$$P = \frac{mgh}{t}$$

For a pump moving a volume of water, find the mass first (for example using density $1000$ kg m$^{-3}$ and volume in m$^3$), then use $W = mgh$.

### 5. Method for power problems

1. Decide what is doing work and what is transferring energy: engine, motor, resistance, gravity.
2. Use $P = W/t$ when a total work and a time are given.
3. Use $P = Fv$ when a force and a speed are given; remember $v$ is m s$^{-1}$ and $F$ is the driving force at that moment, not the resultant.
4. For a car: find the driving force from the power and speed, then subtract the resistance to get the resultant, then use $F = ma$.
5. Check the units: answer in W (or kW), and convert km/h to m s$^{-1}$ by dividing by 3.6.

### 6. Efficiency

Some power is always lost (to heat, sound). If the useful power out is $P_{\text{out}}$ and the total power input is $P_{\text{in}}$:

$$\text{efficiency} = \frac{P_{\text{out}}}{P_{\text{in}}} \times 100\%$$

An efficiency can never exceed 100%; a value above 100% means the data or calculation is wrong.

## Key terms

| Term | Meaning |
| --- | --- |
| Power | The rate of doing work or transferring energy, $P = W/t$, in watts (W). |
| Watt | The SI unit of power; 1 W = 1 J s$^{-1}$. |
| $P = Fv$ | Power of a force moving its point of application at speed $v$ in the direction of the force. |
| Driving force | The forward force from an engine or motor, in N. |
| Resistance | The total force opposing motion (friction, air drag), in N. |
| Constant speed | Motion with zero acceleration, so the driving force equals the resistance. |
| Maximum speed | The speed at which the driving force (from the available power) equals the resistance. |
| Component of weight on a slope | $mg\sin\theta$ down the slope, in N. |
| Work done against gravity | $mgh$, energy needed to raise a mass vertically, in J. |
| Efficiency | The ratio of useful power out to total power in, as a percentage. |
| Average power | Total work divided by total time, in W. |
| Instantaneous power | The rate of work at a particular instant, $Fv$ at that speed, in W. |

## Worked examples

### Example 1: car at constant speed on a level road (3 marks)

A car travels at a constant speed of 30 m s$^{-1}$ on a level road against a total resistance of 600 N. Find the useful power developed by the engine.

1. At constant speed, driving force $F = R = 600$ N (B1).
2. $P = Fv = 600 \times 30$ (M1).
3. $P = 18\,000$ W $= 18$ kW (A1).

### Example 2: car climbing a slope (4 marks)

A car of mass 1200 kg travels at a constant speed of 20 m s$^{-1}$ up a slope inclined at $\sin\theta = \frac{1}{20}$ to the horizontal, against a resistance of 500 N. Find the useful power of the engine ($g = 9.8$ m s$^{-2}$).

1. Weight component down the slope $= mg\sin\theta = 1200 \times 9.8 \times \frac{1}{20} = 588$ N (M1).
2. Driving force $F = 500 + 588 = 1088$ N (M1).
3. $P = Fv = 1088 \times 20 = 21\,760$ W (M1).
4. $P = 21.8$ kW (3 s.f.) (A1).

### Example 3: pumping water (3 marks)

A pump raises 600 kg of water per minute through a vertical height of 15 m. Find the useful power of the pump ($g = 9.8$ m s$^{-2}$).

1. Work done per minute $= mgh = 600 \times 9.8 \times 15 = 88\,200$ J (M1).
2. Time $= 60$ s, so $P = \frac{88\,200}{60}$ (M1).
3. $P = 1470$ W $= 1.47$ kW (A1).

### Example 4: power, resistance and acceleration (4 marks)

A car of mass 1200 kg has an engine delivering a constant useful power of 40 kW on a level road. The total resistance is 800 N. Find the maximum speed, and find the acceleration when the car is travelling at 20 m s$^{-1}$.

1. At maximum speed $F = R = 800$ N and $P = Fv$, so $v_{\max} = \frac{40\,000}{800} = 50$ m s$^{-1}$ (M1, A1).
2. At $v = 20$ m s$^{-1}$: $F = \frac{P}{v} = \frac{40\,000}{20} = 2000$ N (M1).
3. Resultant force $= 2000 - 800 = 1200$ N; $a = \frac{1200}{1200}$ (M1).
4. $a = 1$ m s$^{-2}$ (A1).

## Exam technique and mark-scheme wording

- Write "At constant speed, driving force = resistance" before using $P = Fv$. This is often a B1 or M1 on its own.
- Show the slope part separately: "$mg\sin\theta = 1200 \times 9.8 \times \frac{1}{20} = 588$ N" earns the M1 for resolving the weight.
- In $P = Fv$, use the driving force, not the resultant force. A common error is to write $P = (\text{resultant})v$.
- For maximum speed, write "maximum speed occurs when $F = R$ and $P = Fv$".
- Convert km/h to m s$^{-1}$ by dividing by 3.6 before calculating (for example 72 km/h = 20 m s$^{-1}$).
- State units: W or kW for power, N for force, m s$^{-1}$ for speed, m s$^{-2}$ for acceleration.
- Round only at the end; give 3 significant figures unless the question asks for another accuracy.

## Common examiner mistakes

1. **Using the resultant force in $P = Fv$.** $P = Fv$ uses the driving force that does the work; find the resultant separately with $F - R = ma$.
2. **Forgetting the weight component on a slope.** On an incline the driving force must balance both the resistance and $mg\sin\theta$.
3. **Not converting km/h.** A speed of 72 km/h is 20 m s$^{-1}$, not 72.
4. **Mixing minutes and seconds.** Convert the time to seconds before dividing work by time.
5. **Using $P = W/t$ for an accelerating car over a time when the speed is changing.** Use $P = Fv$ at a given instant; $W/t$ gives only average power.
6. **Saying power and work are the same thing.** Work is energy transferred (J); power is the rate (W).
7. **Assigning an efficiency above 100%.** Check that the useful output is not larger than the total input; re-read which quantity is meant.
8. **Rounding the maximum speed too early**, then getting a slightly wrong acceleration in the next part.

## Self-check quiz

1. A force of 50 N acts in the direction of motion of a body moving at 12 m s$^{-1}$. Find the power developed.
2. A machine does 3000 J of work in 20 s. Find its average power.
3. A car travels at a constant 25 m s$^{-1}$ on a level road with an engine power of 20 kW. Find the total resistance.
4. A pump lifts 200 kg of water through 10 m in 40 s. Find its useful power ($g = 9.8$ m s$^{-2}$).
5. A car of mass 800 kg travels at a constant 15 m s$^{-1}$ up a slope of 1 in 10 (so $\sin\theta = 0.1$) against a resistance of 400 N. Find the useful power ($g = 9.8$ m s$^{-2}$).
6. An engine delivers 30 kW against a resistance of 600 N on a level road. Find the maximum speed.
7. A sprinter of mass 70 kg accelerates from rest to 8 m s$^{-1}$ in 4 s. Find her average useful power over this time.
8. Explain why the power of an engine, and not just its force, describes how well it performs.

```youtube
id: dVM2Q-kurtw
title: OCR MEI Mechanics Minor B: Power: 01 Introduction to Power
channel: TLMaths
```

```youtube
id: SwRNUDZD9J0
title: OCR MEI Mechanics Minor B: Power: 10 Work, Energy & Power Example
channel: TLMaths
```

## Self-check answers

1. $P = Fv = 50 \times 12 = 600$ W. (M1, A1)
2. $P = W/t = 3000/20 = 150$ W. (M1, A1)
3. $F = P/v = 20\,000/25 = 800$ N; at constant speed $R = 800$ N. (M1, A1)
4. $W = mgh = 200 \times 9.8 \times 10 = 19\,600$ J; $P = 19\,600/40 = 490$ W. (M1, A1)
5. $mg\sin\theta = 800 \times 9.8 \times 0.1 = 784$ N; $F = 784 + 400 = 1184$ N; $P = 1184 \times 15 = 17\,760$ W $\approx 17.8$ kW. (M1, A1, A1)
6. $v_{\max} = P/R = 30\,000/600 = 50$ m s$^{-1}$. (M1, A1)
7. $KE = \frac12(70)(8^2) = 2240$ J; $P = 2240/4 = 560$ W. (M1, A1)
8. Power measures how quickly the engine transfers energy; two engines may provide the same force, but the one that can keep doing so at higher speed has greater power and gives a higher maximum speed. (B1)
