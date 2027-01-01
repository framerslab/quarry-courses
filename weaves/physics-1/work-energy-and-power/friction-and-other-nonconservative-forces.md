---
id: "8b258170-ef25-5fb8-8427-c161f0f56ec1"
slug: friction-and-other-nonconservative-forces
title: Friction and other nonconservative forces
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Friction and other nonconservative forces

## In plain words

Slide a book across a table and it stops. Its kinetic energy is gone, and no height or spring holds it. Rub your hands together hard and you feel where such energy goes: they get warm. The book and the table warm up as well, too little to notice. Friction has turned the energy of the motion into **thermal energy**, the energy of the disordered motion of the tiny particles inside things. A force whose work depends on the path is called a **nonconservative force**. Friction is one, and air drag is another. The push of a hand or a motor is given no potential energy here, so its work is written in as well. Do that, and the books balance: the mechanical energy at the start, plus what pushes put in, minus what friction made thermal, is the mechanical energy at the end.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: K + U (J) along the slide
    data:
      values:
      - d: 0
        E: 235.2
      - d: 5
        E: 96
    layer:
    - mark: line
      encoding:
        x:
          field: d
          type: quantitative
          title: Distance slid (m)
        "y":
          field: E
          type: quantitative
          title: K + U (J)
          scale:
            domain:
            - 0
            - 300
    - mark: text
      data:
        values:
        - d: 0.6
          E: 236
          label: "235.2 J"
        - d: 4.6
          E: 122
          label: "96 J"
      encoding:
        x:
          field: d
          type: quantitative
        "y":
          field: E
          type: quantitative
        text:
          field: label
caption: The parcel of this lesson's example on its chute. K + U falls by 27.84 J for each meter it slides, and 27.84 N is the friction force.
```

![K + U (J) along the slide. K + U (J) by Distance slid (m). 235.2 at 0 and 96 at 5. Marked: 235.2 J and 96 J.](./assets/diagrams/friction-and-other-nonconservative-forces-picture-1.svg)

## Why it works

Kinetic friction from a surface at rest points against the motion at every moment, at 180° to it. In each short step its work is −f_{k} times the length of the step. Over the whole path that makes −f_{k}d, where d is the length of the path and not the displacement. Put it into W_{nc} = ΔK + ΔU and move it across: f_{k}d now stands on the final side, beside K_{f} and U_{f}. It has left the mechanical energy but has not vanished. Careful measurements find almost all of it again as the warming of the two surfaces, and the rest in sound and wear. No experiment has found energy made from nothing or lost into nothing.

## The rule

For a kinetic friction force f_{k} from a surface at rest, constant along a path of length d, K_{i} + U_{i} + W_{other} = K_{f} + U_{f} + f_{k}d. Here W_{other} is the work of the other nonconservative forces, such as pushes, pulls, motors and air drag, each with its sign. With the little that goes into sound and wear left out, the thermal energy made is ΔE_{th} = f_{k}d, shared by the object and the surface. Law of **conservation of energy**: energy changes its form or passes from one thing to another, but the total, with every form and everything that takes part counted, stays the same.

## How to do it

1. Choose two moments and write K and U for each, as before.
2. Find the friction force. For sliding on a surface, f_{k} = μ_{k}F_{N}. On a level floor with no other vertical force, F_{N} = mg.
3. Measure d along the path that was slid, and put f_{k}d on the final side.
4. Put the work of pushes, pulls and motors on the initial side, with its sign.
5. Solve. Then check that f_{k}d is not more than the energy there was to lose. If it is, the object stopped earlier.

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/example
title: A parcel on a chute
q: A 12 kg parcel starts from rest at the top of a straight chute 5.0 m long that drops 2.0 m. It reaches the bottom at 4.0 m/s. How much thermal energy did friction make, and how large was the friction force if it was constant?
steps:
- do: 'At the top: K_{i} = 0 and U_{i} = 12 × 9.8 × 2.0 = 235.2 J.'
  because: Take y = 0 at the bottom of the chute.
- do: 'At the bottom: K_{f} = [[1|2]] × 12 × 4.0² = 96 J and U_{f} = 0.'
  because: The parcel moves at 4.0 m/s at the level y = 0.
- do: "235.2 = 96 + f_{k}d, so f_{k}d = 139.2 J."
  because: No other force does work, since the normal force is at 90° to the motion.
- do: f_{k} = [[139.2|5.0]] = 27.84 N ≈ 27.8 N.
  because: The parcel slid 5.0 m along the chute, so d is 5.0 m and not the 2.0 m of height.
a: "139.2 J of thermal energy\nabout 27.8 N of friction"
check: Along the chute the weight has the part 117.6 × [[2.0|5.0]] = 47.04 N. The net force is 47.04 − 27.84 = 19.2 N, so a = 1.6 m/s², and v² = 2 × 1.6 × 5.0 = 16 = 4.0².
```

## The trap

Using the displacement for friction. Push a box 3 m out and 3 m back and its displacement is 0, but friction acted along 6 m of path. For friction, d is always the length of the path that was slid.

## Other ways to see it

```quarry-ways
- label: A toll on every meter
  text: A friction force of 30 N takes 30 J from each meter you slide, because a newton is a joule per meter. Ten meters cost 300 J, whether they lead somewhere or back to where you began.
- label: The books of one slide
  text: A 10 kg box moving at 4 m/s carries 80 J of kinetic energy. It crosses 3 m of rough floor with a friction force of 20 N. The toll is 60 J, and 20 J is left, a speed of 2 m/s.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - K before
        - "80 J"
      - - Friction
        - − 20 N × 3 m
      - - K after
        - "20 J"
    caption: "80 − 60 = 20 J. The other 60 J warms the box and the floor."
```

## Common mistakes

```quarry-counter
- wrong: Friction destroys energy.
  why: The surfaces are warmer afterward. The energy is there, spread over countless particles, in a form that will not push the book back.
  right: Friction from a surface at rest takes mechanical energy away from a thing that slides over it. The total energy stays the same.
- wrong: The work of friction is always negative.
  why: Put a box on the bed of a truck that drives off. Static friction from the bed points forward, along the motion of the box, and it is what speeds the box up.
  right: Friction from a surface at rest does negative work on something that slides over it. For other cases, look at the direction of the force and the motion.
```

## Tips

- A distance or a K_{f} that comes out negative means that the final moment you chose is never reached. Often friction has stopped the object before.
- Write f_{k}d on the final side as a positive number, and you will not lose its sign.

## Reminders

```quarry-remind
- skill: Friction, drag, and terminal velocity
  text: While surfaces slide, f_{k} = μ_{k}F_{N}, and it points against the sliding.
- skill: Conservation of mechanical energy
  text: W_{nc} = ΔK + ΔU. With W_{nc} = 0 you are back at K_{i} + U_{i} = K_{f} + U_{f}.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/ladder/rung-1-how-far-does-it-slide
  title: 'Rung 1: how far does it slide'
  q: A 1.5 kg book leaves your hand at 2.8 m/s and slides along a level table with μ_{k} = 0.25. How far does it go?
  steps:
  - do: K_{i} = [[1|2]] × 1.5 × 2.8² = 5.88 J, and K_{f} = 0.
    because: It slides to a stop, and U_{g} does not change on a level table.
  - do: f_{k} = 0.25 × 1.5 × 9.8 = 3.675 N.
    because: On a level table the normal force equals the weight.
  - do: "5.88 = 3.675d, so d = 1.6 m."
    because: All of the kinetic energy becomes thermal energy.
  a: "1.6 m"
  check: 'With letters the mass cancels: d = [[v²|2μ_{k}g]] = [[7.84|4.9]] = 1.6 m.'
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/ladder/rung-2-a-pull-against-friction
  title: 'Rung 2: a pull against friction'
  q: You pull a 20 kg sled from rest over 15 m of level snow with a level force of 45 N. The friction force is 30 N. How much thermal energy is made, and how fast is the sled at the end?
  steps:
  - do: 'Your work: W_{other} = 45 × 15 = 675 J.'
    because: Your pull points along the motion.
  - do: 'Thermal energy: 30 × 15 = 450 J.'
    because: ΔE_{th} = f_{k}d.
  - do: "0 + 675 = K_{f} + 450, so K_{f} = 225 J."
    because: What you put in is either motion or thermal energy at the end.
  - do: v = √{[[2 × 225|20]]} = √{22.5} ≈ 4.74 m/s.
    because: Solve K = [[1|2]]mv².
  a: "450 J of thermal energy\nabout 4.74 m/s"
  check: The net force is 15 N, so a = 0.75 m/s², and v² = 2 × 0.75 × 15 = 22.5.
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/ladder/rung-3-up-the-ramp-and-back
  title: 'Rung 3: up the ramp and back'
  q: A 2.0 kg block slides onto a ramp at 6.0 m/s. It goes 2.5 m along the ramp, which brings it 1.5 m higher, stops, and slides back down. How fast is it when it reaches the foot of the ramp again?
  steps:
  - do: 'On the way up: 36 = 2.0 × 9.8 × 1.5 + f_{k}d = 29.4 + f_{k}d, so f_{k}d = 6.6 J.'
    because: K_{i} = [[1|2]] × 2.0 × 6.0² = 36 J, and at the highest point K = 0.
  - do: On the way down friction takes another 6.6 J.
    because: The normal force is the same, so f_{k} is the same, and the path is 2.5 m again.
  - do: K_{f} = 29.4 − 6.6 = 22.8 J, so v = √{22.8} ≈ 4.77 m/s.
    because: With m = 2.0 kg, [[1|2]]mv² is v².
  a: about 4.77 m/s
  check: Over the round trip U_{g} ends where it began, the path is 5.0 m, and 36 − 13.2 = 22.8 J.
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/ladder/rung-4-a-rough-strip-and-a-spring
  title: 'Rung 4: a rough strip and a spring'
  q: A 0.40 kg puck moving at 5.0 m/s crosses a rough strip 3.0 m wide with μ_{k} = 0.20. The rest of the level floor is smooth. Beyond the strip it runs straight into a relaxed spring with k = 100 N/m, which throws it back. How far is the spring squeezed, and does the puck get back across the strip?
  steps:
  - do: 'K before the strip: [[1|2]] × 0.40 × 5.0² = 5.0 J. The strip takes 0.20 × 0.40 × 9.8 × 3.0 = 2.352 J.'
    because: f_{k} = μ_{k}mg on a level floor, times the 3.0 m of rough path.
  - do: 'At the largest squeeze 5.0 − 2.352 = 2.648 J is in the spring: [[1|2]] × 100 × x² = 2.648, so x ≈ 0.230 m.'
    because: The puck stops there for an instant, so K = 0.
  - do: The spring gives the 2.648 J back, and the strip takes 2.352 J again. K = 0.296 J is left, so the puck gets across, at v = √{[[2 × 0.296|0.40]]} ≈ 1.22 m/s.
    because: The spring force is conservative, and friction is not.
  a: |-
    The spring is squeezed by about 0.230 m
    Yes, the puck gets back across, at about 1.22 m/s
  check: The spring at 0.230 m holds [[1|2]] × 100 × 0.230² ≈ 2.65 J, as found. Over both crossings friction takes 2 × 2.352 = 4.704 J of the 5.0 J, and [[1|2]] × 0.40 × 1.22² ≈ 0.30 J is what is left.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/flash/how-much-thermal-energy-does-kinetic
  q: A block slides a distance d over a surface at rest, against a steady kinetic friction f_{k}. How much thermal energy is made, with sound and wear left out?
  a: f_{k}d, shared by the object and the surface.
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/flash/a-crate-is-slid-4-m
  q: A crate is slid 4 m out and 4 m back. Which distance goes into the work of friction?
  a: "8 m, the length of the path. The displacement of 0 does not enter."
- id: physics-1/work-energy-and-power/friction-and-other-nonconservative-forces/flash/a-skidding-tire-takes-500-j
  q: A skidding tire takes 500 J out of a bicycle's motion on a level road. Where does this energy go?
  a: Almost all of it goes into thermal energy of the tire and the road. The total energy has not changed.
```
