**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MD2.

## What you need to know

Angular speed tells you how fast a radius turns. It can be measured in **radians per second** or in **revolutions per unit time** (for example revolutions per minute, rpm). Every formula in circular motion, such as $v=r\omega$ and $a=r\omega^2$, needs $\omega$ in radians per second. This note teaches the conversions and how to use them reliably. It links to MD1 (motion in a circle at constant speed), radians, and arcs and small angles.

**Analogy:** a bicycle wheel's speed can be quoted as "one turn per second" or as "about 6.3 radians per second". Both describe the same spin. The radian figure is the one you need for calculations, because arc length, speed and acceleration are all built on radians.

### 1. The radian and the angle turned

One **radian** is the angle at the centre of a circle that cuts off an arc of length equal to the radius. All the way round the circle, arc length $2\pi r$, so
$$1\text{ full revolution}=2\pi\text{ radians}=360^\circ.$$
So to convert:

| From | To radians | Multiply by |
| --- | --- | --- |
| degrees | radians | $\pi/180$ |
| revolutions | radians | $2\pi$ |
| revolutions per second (rev s$^{-1}$, or Hz) | rad s$^{-1}$ | $2\pi$ |
| revolutions per minute (rpm) | rad s$^{-1}$ | $2\pi/60=\pi/30$ |
| revolutions per hour (rev h$^{-1}$) | rad s$^{-1}$ | $2\pi/3600=\pi/1800$ |

Going the other way, for example rad s$^{-1}$ to rpm, multiply by $30/\pi$.

The angle swept in time $t$ by a particle moving at constant angular speed $\omega$ is
$$\theta=\omega t\quad(\theta\text{ in radians}).$$
For non-uniform motion, the average angular speed is $\omega_{\text{av}}=\dfrac{\theta}{t}$, with $\theta$ again in radians.

### 2. Speed, period and frequency from angular speed

For a particle on a circle of radius $r$:
$$v=r\omega,\qquad T=\frac{2\pi}{\omega}=\frac{2\pi r}{v},\qquad f=\frac{1}{T}=\frac{\omega}{2\pi}.$$
Here $T$ is the period (seconds for one revolution) and $f$ is the frequency (revolutions per second). Notice that $f$ is measured in revolutions per second, not in rad s$^{-1}$: if $f$ is in rev s$^{-1}$, then $\omega=2\pi f$.

Also useful: $a=\dfrac{v^2}{r}=r\omega^2=v\omega$, with $\omega$ in rad s$^{-1}$.

### 3. Numbered method for questions using revolutions

1. Write down the angle turned in **radians**: one revolution $=2\pi$ rad.
2. Find the angular speed in rad s$^{-1}$: $\omega=\dfrac{\text{angle in rad}}{\text{time in s}}$, or convert rpm using $\omega=\text{rpm}\times\dfrac{\pi}{30}$.
3. Check the units: seconds with rad s$^{-1}$, minutes with rev min$^{-1}$. Convert times (1 min = 60 s, 1 h = 3600 s).
4. Use $v=r\omega$ for the speed of a point at radius $r$, and $a=r\omega^2$ for its acceleration towards the centre.
5. If the answer is asked in revolutions per minute or per second, convert back at the end: $\text{rpm}=\omega\times\dfrac{30}{\pi}$ and $\text{rev s}^{-1}=\dfrac{\omega}{2\pi}$.

### 4. Connected rotating parts: pulleys, belts and gears

When two wheels are joined by a belt (or are in contact without slipping), the **belt speed is the same** at both rims: $r_1\omega_1=r_2\omega_2$. If one wheel drives the other, the smaller wheel turns faster. For gears in mesh the same rim-speed condition applies. The angular speeds are then in the inverse ratio of the radii (or teeth numbers). The belt speed is the linear speed $v$ of a point on either rim.

### 5. Earth's rotation (an application)

The Earth spins once on its axis in about 24 hours. Its angular speed is
$$\omega=\frac{2\pi}{24\times3600}=\frac{2\pi}{86400}=7.27\times10^{-5}\,\text{rad s}^{-1}.$$
A point on the equator is at radius $R\approx6.4\times10^6\,\text{m}$ from the axis, so its speed is $v=R\omega\approx6.4\times10^6\times7.27\times10^{-5}\approx465\,\text{m s}^{-1}$. At latitude $\theta$, the radius of the circle the point moves on is $R\cos\theta$, so the speed is smaller: $v=R\omega\cos\theta$. The model treats the Earth as a sphere and a solar day as exactly 24 hours, which are approximations.

### 6. Assumptions and checks

- All angular speeds must be in rad s$^{-1}$ before using $v=r\omega$ or $a=r\omega^2$.
- For a belt, both pulleys share the same belt speed if the belt does not slip.
- Average angular speed $\theta/t$ is valid for constant (or average) motion only; if the question says the wheel speeds up or slows down, only an average can be found from the given data unless more information is given.
- Keep radians: do not switch to degrees inside a calculation.

## Key terms

| Term | Meaning |
| --- | --- |
| Radian | Angle at the centre of a circle that cuts off an arc equal to the radius |
| Revolution | One full turn, equal to $2\pi$ radians or $360^\circ$ |
| Angular speed $\omega$ | Angle swept by a radius per unit time, in rad s$^{-1}$ |
| Revolutions per minute (rpm) | Number of complete turns in one minute; $1\,\text{rpm}=\pi/30\,\text{rad s}^{-1}$ |
| Period $T$ | Time for one complete revolution, $T=2\pi/\omega$ |
| Frequency $f$ | Revolutions per second, $f=\omega/2\pi$ |
| Average angular speed | Total angle in radians divided by total time |
| Belt speed | Linear speed of the rim of each pulley joined by a non-slipping belt |
| Driven pulley | The pulley turned by the belt or by contact with another wheel |
| Gear ratio | Ratio of angular speeds of two meshing gears, inverse to their tooth numbers |
| Latitude $\theta$ | Angle north or south of the equator; the radius of rotation is $R\cos\theta$ |
| Arc length | $s=r\theta$, with $\theta$ in radians |
| Conversion factor | $\pi/30$ from rpm to rad s$^{-1}$; $30/\pi$ from rad s$^{-1}$ to rpm |
| Dimensionless angle | Radians are a ratio of lengths (arc divided by radius), so no unit is attached to the angle |

## Worked examples

### Example 1: a wheel at 300 rpm (5 marks)

A wheel of radius $0.4\,\text{m}$ spins at $300\,\text{rpm}$. Find its angular speed in rad s$^{-1}$, the speed of a point on the rim, and the period.

1. Convert: $\omega=300\times\dfrac{2\pi}{60}=300\times\dfrac{\pi}{30}=10\pi\,\text{rad s}^{-1}=31.4\,\text{rad s}^{-1}$ (3 s.f.). (M1, A1)
2. Rim speed: $v=r\omega=0.4\times10\pi=4\pi=12.6\,\text{m s}^{-1}$ (3 s.f.). (M1, A1)
3. Period: $T=\dfrac{2\pi}{\omega}=\dfrac{2\pi}{10\pi}=0.2\,\text{s}$. (B1)

### Example 2: from rim speed back to rev/min (4 marks)

A point on the rim of a rotating disc of radius $0.15\,\text{m}$ moves at $3\,\text{m s}^{-1}$. Find the angular speed of the disc in rad s$^{-1}$ and in rpm, and the period of the rotation.

1. $\omega=\dfrac{v}{r}=\dfrac{3}{0.15}=20\,\text{rad s}^{-1}$. (M1, A1)
2. In rpm: $\omega\times\dfrac{30}{\pi}=20\times\dfrac{30}{\pi}=\dfrac{600}{\pi}=191\,\text{rpm}$ (3 s.f.). (M1)
3. Period: $T=\dfrac{2\pi}{20}=0.314\,\text{s}$ (3 s.f.). (A1)

### Example 3: a satellite in orbit (5 marks)

A satellite orbits the Earth in a circle of radius $4.22\times10^7\,\text{m}$ once every 24 hours. Find its angular speed in rad s$^{-1}$ and its speed. Use $\pi=3.142$.

1. Period in seconds: $T=24\times3600=86400\,\text{s}$. (M1)
2. $\omega=\dfrac{2\pi}{T}=\dfrac{2\pi}{86400}=7.272\times10^{-5}\,\text{rad s}^{-1}$. (M1, A1)
3. $v=r\omega=4.22\times10^7\times7.272\times10^{-5}=3069\,\text{m s}^{-1}\approx3.07\times10^3\,\text{m s}^{-1}$. (M1, A1)

### Example 4: two pulleys joined by a belt (5 marks)

Two fixed pulleys of radii $0.12\,\text{m}$ and $0.30\,\text{m}$ are joined by a belt that does not slip. The smaller pulley rotates at $600\,\text{rpm}$. Find the belt speed and the angular speed of the larger pulley in rpm.

1. Small pulley: $\omega_1=600\times\dfrac{\pi}{30}=20\pi\,\text{rad s}^{-1}$. (M1)
2. Belt speed: $v=r_1\omega_1=0.12\times20\pi=2.4\pi=7.54\,\text{m s}^{-1}$ (3 s.f.). (M1, A1)
3. Same belt speed at the large pulley: $\omega_2=\dfrac{v}{r_2}=\dfrac{2.4\pi}{0.30}=8\pi\,\text{rad s}^{-1}$. (M1)
4. In rpm: $8\pi\times\dfrac{30}{\pi}=240\,\text{rpm}$. Equivalently $600\times\dfrac{0.12}{0.30}=240$. (A1)

## Exam technique and mark-scheme wording

- **Convert to rad s$^{-1}$ immediately.** Write "$\omega=300\times\pi/30=10\pi$ rad s$^{-1}$" as a line of working; it usually earns a method mark even when the rest goes wrong.
- **Show the conversion factor.** Writing $\dfrac{2\pi}{60}$ is safer than quoting $\pi/30$ from memory, and shows the examiner where the number came from.
- **Quote the standard results.** $v=r\omega$, $T=2\pi/\omega$, $a=r\omega^2$; "where $\omega$ is in rad s$^{-1}$" earns the accuracy mark when the question asks for a speed.
- **Read the question's unit.** "Find the angular speed in revolutions per minute" means you must convert back at the end. Leaving the answer in rad s$^{-1}$ scores no accuracy mark.
- **Time units.** 1 minute = 60 s, 1 hour = 3600 s. Errors here lose all subsequent marks.
- **Connected wheels (AO2/AO3).** Say why the belt speeds are equal: "the belt does not slip, so the speed of the belt, and of each rim, is the same: $r_1\omega_1=r_2\omega_2$."
- **"Give your answer to 3 significant figures"**: round only at the end, and keep the exact form (for example $10\pi$) in the working.
- **Allow**: answers that use $\pi\approx3.14$ or the calculator $\pi$ value may differ in the last digit; check your answer is within tolerance. **Do not accept** an angular speed quoted in rad s$^{-1}$ when rpm is asked for.
- **Direction and wording.** Angular speed is a magnitude; say "the disc makes 240 revolutions per minute", not "the disc has angular speed 240 rpm" when the mark scheme expects rad s$^{-1}$ working.

## Common examiner mistakes

1. **Substituting rpm straight into $v=r\omega$ or $a=r\omega^2$.** Always convert: $\omega=\text{rpm}\times\pi/30$.
2. **Using $\omega=2\pi f$ with $f$ in rpm.** $f$ must be in rev s$^{-1}$. $600\,\text{rpm}$ is $10\,\text{rev s}^{-1}$, so $\omega=20\pi$ rad s$^{-1}$.
3. **Confusing period and frequency.** Period is seconds per revolution; frequency is revolutions per second. $T=1/f$.
4. **Forgetting the $2\pi$ for a full revolution.** One revolution is $2\pi$ rad, not $360$ rad (degrees) and not $1$ rad.
5. **Mixing minutes and seconds.** $600\,\text{rpm}$ is $10$ rev s$^{-1}$; if you divide by 60 twice, or not at all, the answer is out by a factor of 60.
6. **For connected pulleys, assuming the angular speeds are equal.** It is the rim (belt) speeds that are equal; the smaller pulley turns faster: $\omega_2=\omega_1 r_1/r_2$.
7. **Leaving radians off the angle when using arc length.** $\theta$ in $s=r\theta$ must be in radians; degrees need $s=r\theta\times\pi/180$.
8. **Rounding $\pi$ too early.** Using $\pi=3$ gives answers that are 4–5 % out and loses accuracy marks.

## Self-check quiz

1. Convert $45\,\text{rpm}$ to rad s$^{-1}$.
2. Convert an angular speed of $15\,\text{rad s}^{-1}$ to revolutions per minute.
3. A circular saw blade of radius $0.18\,\text{m}$ spins at $2400\,\text{rpm}$. Find its angular speed in rad s$^{-1}$ and the speed of a tooth on the rim.
4. A wheel of radius $0.45\,\text{m}$ rolls so that a point on the rim has speed $30\,\text{m s}^{-1}$. Find the angular speed in rad s$^{-1}$, in rpm, and the period.
5. A particle moves round a circle through 15 revolutions in $10\,\text{s}$. Find its angular speed in rad s$^{-1}$ and its period.
6. The Earth rotates once in 24 hours and has equatorial radius $6.4\times10^6\,\text{m}$. Find the angular speed and the speed of a point on the equator. At latitude $60^\circ$, the radius of the circle is $R\cos60^\circ$; find the speed there.
7. Two pulleys of radii $0.05\,\text{m}$ and $0.12\,\text{m}$ are joined by a belt. The smaller rotates at $720\,\text{rpm}$. Find the angular speed of the larger in rpm.
8. A wheel's angular speed falls steadily from $900\,\text{rpm}$ to $300\,\text{rpm}$ in $5\,\text{s}$. Find its mean angular speed in rad s$^{-1}$ and the total angle turned in revolutions.

```youtube
id: DYizdmRBK4U
title: Angular Speed - What is it and its connection with speed? : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $\omega=45\times\dfrac{\pi}{30}=1.5\pi=4.71\,\text{rad s}^{-1}$ (3 s.f.). (M1, A1)
2. $15\times\dfrac{30}{\pi}=\dfrac{450}{\pi}=143\,\text{rpm}$ (3 s.f.). (M1, A1)
3. $\omega=2400\times\dfrac{\pi}{30}=80\pi=251\,\text{rad s}^{-1}$ (3 s.f.); $v=r\omega=0.18\times80\pi=14.4\pi=45.2\,\text{m s}^{-1}$ (3 s.f.). (M1, A1 each)
4. $\omega=\dfrac{v}{r}=\dfrac{30}{0.45}=66.7\,\text{rad s}^{-1}$ (3 s.f.); rpm $=66.7\times\dfrac{30}{\pi}=637\,\text{rpm}$ (3 s.f.); $T=\dfrac{2\pi}{66.67}=0.0942\,\text{s}$ (3 s.f.). (M1, A1 each)
5. Angle $=15\times2\pi=30\pi$ rad; $\omega=\dfrac{30\pi}{10}=3\pi=9.42\,\text{rad s}^{-1}$; $T=\dfrac{2\pi}{3\pi}=0.667\,\text{s}$. (M1, A1, A1)
6. $\omega=\dfrac{2\pi}{86400}=7.27\times10^{-5}\,\text{rad s}^{-1}$; equator: $v=6.4\times10^6\times7.27\times10^{-5}=465\,\text{m s}^{-1}$; at latitude $60^\circ$: radius $=6.4\times10^6\times0.5=3.2\times10^6\,\text{m}$, $v=3.2\times10^6\times7.27\times10^{-5}=233\,\text{m s}^{-1}$. (M1, A1 each)
7. Belt speed equal: $\omega_2=\omega_1\dfrac{r_1}{r_2}=720\times\dfrac{0.05}{0.12}=300\,\text{rpm}$. (M1, A1)
8. $900\,\text{rpm}=30\pi\,\text{rad s}^{-1}$, $300\,\text{rpm}=10\pi\,\text{rad s}^{-1}$; mean $\dfrac{30\pi+10\pi}{2}=20\pi=62.8\,\text{rad s}^{-1}$; angle $=20\pi\times5=100\pi$ rad $=\dfrac{100\pi}{2\pi}=50$ revolutions. (M1, A1, A1)
