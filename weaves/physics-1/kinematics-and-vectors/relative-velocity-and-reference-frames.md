---
id: "1c9dc97a-311f-5349-9fd6-a69e37bc510d"
slug: relative-velocity-and-reference-frames
title: Relative velocity and reference frames
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Relative velocity and reference frames

## In plain words

Every velocity is measured from something, and measuring from something else can give a different answer. Walk at 1.5 m/s toward the front of a train that runs at 20 m/s. The person in the next seat measures 1.5 m/s for you, and someone on the platform measures 21.5 m/s. A kayak on a river is the same story turned sideways: it moves through the water while the water moves past the bank, so the bank sees both motions at once. The velocity of one thing measured from another is called its **relative velocity**. To keep track, write two letters, first the thing that moves, then what it is measured from. v_{KW} is the kayak measured from the water, and v_{WB} is the water measured from the bank.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 12
    - 0
    - K
  - - 12
    - 0
    - 12
    - -5
    - W
  - - 0
    - 0
    - 12
    - -5
    - sum
  guides: []
  angle: []
caption: The river runs down the page; one square is 0.2 m/s. K, the kayak through the water, is 2.4 m/s across. W, the water past the bank, is 1.0 m/s downstream. The bank sees the sum, 2.6 m/s at a slant.
```

![K from (0, 0) to (12, 0). W from (12, 0) to (12, −5). sum from (0, 0) to (12, −5).](./assets/diagrams/relative-velocity-and-reference-frames-picture-1.svg)

## Why it works

Displacements add as arrows. In a short time t the kayak shifts by v_{KW}t over the water while the water shifts by v_{WB}t past the bank. The bank sees the sum, and dividing by t gives the rule. This takes for granted that t is the same for both observers, and at everyday speeds no ordinary stopwatch can tell otherwise. Near the speed of light it fails, and relativity replaces the rule. If one frame moves steadily past another, the added velocity is constant, so both observers measure the same acceleration. That is why a dropped ball falls the same way in a smooth train as on the platform.

## The rule

For three things A, B and C: v_{AC} = v_{AB} + v_{BC}, added as vectors, where v_{AB} is the velocity of A measured from B. Turning the letters around turns the arrow around: v_{BA} = −v_{AB}. So, from two velocities measured from the ground G, v_{AB} = v_{AG} − v_{BG}. This is the Galilean velocity rule. It is for frames that do not turn, and for speeds far below the speed of light.

## How to do it

1. Name each velocity with two letters: the thing that moves, then what it is measured from.
2. Write the chain so that the inner letters match: v_{KB} = v_{KW} + v_{WB}.
3. Choose two axes at right angles, one of them along the crossing. Split every velocity into its parts along them, and add the parts axis by axis.
4. For the time of a crossing at a steady velocity, divide the width by the component straight across. The other component gives the drift.
5. To travel straight across, aim against the current so that the two sideways components cancel. That works only if your speed through the water is greater than the speed of the current.

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/example
title: A kayak on a river
q: A river 60 m wide flows at 1.0 m/s. A kayaker points straight across and paddles at 2.4 m/s through the water. What velocity does the bank see, how long is the crossing, and how far downstream does it end?
steps:
- do: 'v_{KB} = v_{KW} + v_{WB}: 2.4 m/s straight across and 1.0 m/s downstream.'
  because: The W's match, so the bank sees the sum. One part lies on each axis.
- do: 'Speed: √{2.4² + 1.0²} = √{6.76} = 2.6 m/s, at tan^{−1}([[1.0|2.4]]) ≈ 22.6° downstream of straight across.'
  because: The components are at right angles.
- do: 'Time: [[60|2.4]] = 25 s.'
  because: Only the component across the river covers its width.
- do: 'Drift: 1.0 × 25 = 25 m.'
  because: The water carries the kayak for those 25 s.
a: "2.6 m/s, 22.6° downstream of straight across\n25 s\n25 m downstream"
check: The path over the ground is √{60² + 25²} = 65 m long, and 2.6 × 25 = 65 m. Its direction is tan^{−1}([[25|60]]) ≈ 22.6° downstream of straight across, the same angle.
```

## The trap

Adding speeds as plain numbers when the directions differ. A kayak at 2.4 m/s across a current of 1.0 m/s does not move at 3.4 m/s past the bank. The arrows are at right angles, so the speed is √{2.4² + 1.0²} = 2.6 m/s. Speeds add as plain numbers only when both motions point the same way.

## Other ways to see it

```quarry-ways
- label: One second at a time
  text: In one second the kayak moves 2.4 m across the water. In that same second the patch of water under it moves 1.0 m downstream. Put the two moves head to tail, and the kayak has moved √{2.4² + 1.0²} = 2.6 m past the bank, on a slant.
- label: As a chain of letters
  text: 'In v_{KW} + v_{WB} the two W''s stand side by side. They join and drop out, and the outer letters are left: v_{KB}, the kayak measured from the bank. If the inner letters do not match, swap the two terms and look again. A minus sign in front of a term can help too, because it turns the letters around: v_{KW} − v_{BW} is the same as v_{KW} + v_{WB}, and that is a chain.'
```

## Common mistakes

```quarry-counter
- wrong: A faster current gets you across a river sooner, because you move faster over the ground.
  why: The current points along the river. It adds nothing to the component across.
  right: Pointed straight across, the kayak of the example needs the same 25 s with any current. A faster one lands you farther downstream.
- wrong: The person on the train is wrong about your 1.5 m/s, because the ground is what really stands still.
  why: Among frames in steady motion the laws of motion single out none. The ground is one choice, and a handy one.
  right: Both numbers are right, each in its own frame. Say which frame you use.
```

## Tips

- Say it as a sentence: "kayak from the water, plus water from the bank, makes kayak from the bank".
- To see what someone moving sees, subtract that person's velocity from everything.

## Reminders

```quarry-remind
- skill: Vectors and components
  text: 'To subtract a vector, subtract each component: (0, 12) − (3.5, 0) = (−3.5, 12).'
- skill: Projectile and relative motion
  text: The friend by the wall sees the toss plus your walk. That was this rule, with you as the middle letter.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/ladder/rung-1-two-cyclists
  title: 'Rung 1: two cyclists'
  q: On a straight road Ana rides east at 7 m/s and Ben rides west at 5 m/s. What is Ana's velocity measured from Ben?
  steps:
  - do: 'East is positive: v_{AG} = +7 m/s and v_{BG} = −5 m/s.'
    because: Both are measured from the ground.
  - do: v_{AB} = v_{AG} − v_{BG} = 7 − (−5) = +12 m/s.
    because: Subtract the velocity of the one who measures.
  a: "12 m/s east"
  check: In one second Ana's position changes by +7 m and Ben's by −5 m. So her place measured from him changes by 7 − (−5) = +12 m.
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/ladder/rung-2-with-and-against-a-walkway
  title: 'Rung 2: with and against a walkway'
  q: A moving walkway 40 m long runs at 0.80 m/s. You walk on it at 1.2 m/s, measured from the belt. How long does the 40 m take if you walk with it, and if you walk against it?
  steps:
  - do: 'With it: 1.2 + 0.80 = 2.0 m/s over the ground, and [[40|2.0]] = 20 s.'
    because: You measured from the walkway plus the walkway measured from the ground.
  - do: 'Against it: 1.2 − 0.80 = 0.40 m/s over the ground, and [[40|0.40]] = 100 s.'
    because: The two velocities have opposite signs.
  a: "20 s with it\n100 s against it"
  check: Count steps on the belt. With it you walk 1.2 × 20 = 24 m of belt while the belt carries you 16 m, and 24 + 16 = 40. Against it you walk 120 m of belt while it carries you back 80 m, and 120 − 80 = 40.
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/ladder/rung-3-the-velocity-between-two-ships
  title: 'Rung 3: the velocity between two ships'
  q: Ship P sails east at 6.0 m/s and ship Q sails north at 8.0 m/s, both measured from the sea. How does P seem to move when it is watched from Q?
  steps:
  - do: 'East is +x and north is +y: v_{PS} = (6.0, 0) and v_{QS} = (0, 8.0) m/s.'
    because: S is the sea, the frame of both numbers.
  - do: v_{PQ} = v_{PS} − v_{QS} = (6.0, −8.0) m/s.
    because: Subtract the velocity of the one who watches, component by component.
  - do: 'Speed: √{36 + 64} = 10 m/s, at tan^{−1}([[8.0|6.0]]) ≈ 53.1° south of east.'
    because: +x is east, and a negative y component points south.
  a: at 10 m/s, 53.1° south of east
  check: v_{PQ} + v_{QS} = (6.0, −8.0) + (0, 8.0) = (6.0, 0), which is v_{PS}.
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/ladder/rung-4-aim-against-the-current
  title: 'Rung 4: aim against the current'
  q: The kayaker of the worked example, 2.4 m/s through the water on a river that is 60 m wide and flows at 1.0 m/s, now wants to land straight across. In which direction must she point, and how long does it take?
  steps:
  - do: Her upstream component must be 1.0 m/s, so 2.4 sin α = 1.0 and α = sin^{−1}([[1.0|2.4]]) ≈ 24.6° upstream of straight across.
    because: The upstream part must cancel the current. The angle α is measured from straight across, so the upstream part takes the sine. The key sin^{−1} turns a sine back into its angle.
  - do: 'Across: √{2.4² − 1.0²} = √{4.76} ≈ 2.18 m/s.'
    because: Her 2.4 m/s is the longest side of the triangle now.
  - do: 'Time: [[60|2.18]] ≈ 27.5 s.'
    because: Width over the component across.
  a: "24.6° upstream of straight across\nabout 27.5 s"
  check: "2.4 sin 24.6° ≈ 1.0 m/s, which cancels the current. 2.4 cos 24.6° ≈ 2.18 m/s, and 2.18 × 27.5 ≈ 60 m, the width."
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/ladder/rung-5-find-the-missing-link
  title: 'Rung 5: find the missing link'
  q: A drone must fly due north over the ground at 12 m/s while the air moves due east at 3.5 m/s. What velocity must it have through the air?
  steps:
  - do: The chain is v_{DG} = v_{DA} + v_{AG}, so v_{DA} = v_{DG} − v_{AG}.
    because: D is the drone, A the air, G the ground. The first link is the unknown.
  - do: v_{DA} = (0, 12) − (3.5, 0) = (−3.5, 12) m/s.
    because: East is +x and north is +y.
  - do: 'Speed: √{12.25 + 144} = √{156.25} = 12.5 m/s, at tan^{−1}([[3.5|12]]) ≈ 16.3° west of north.'
    because: The x component is negative, so the drone points a little west, into the wind.
  a: "12.5 m/s through the air, 16.3° west of north"
  check: 'Add the air back: (−3.5, 12) + (3.5, 0) = (0, 12), due north at 12 m/s.'
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/flash/finish-the-chain-v-pg-v-pt
  q: 'Finish the chain: v_{PG} = v_{PT} + ?, for a passenger P, a train T and the ground G.'
  a: v_{TG}, the train measured from the ground.
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/flash/two-cars-drive-the-same-way
  q: Two cars drive the same way, one at 28 m/s and one behind it at 23 m/s. What does the slower driver measure for the faster car?
  a: "5 m/s forward, because 28 − 23 = 5."
- id: physics-1/kinematics-and-vectors/relative-velocity-and-reference-frames/flash/which-part-of-a-boat-s-velocity
  q: Which part of a boat's velocity sets the time of a river crossing?
  a: The component straight across the river. The part along the river sets only the drift.
```
