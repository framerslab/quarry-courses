---
id: "04b4fb93-bc91-5243-9896-42d1e5a32cbd"
slug: conservation-of-momentum
title: Conservation of momentum
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/conservation-of-momentum
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Conservation of momentum

## In plain words

Sit in an office chair on smooth wheels, facing a friend in another one, and push off against each other's hands. You roll apart. Before the push the total momentum was 0. Afterward yours and your friend's are equal in size and opposite in sign, so they still add up to 0, and the heavier of you, with the chair counted in, rolls more slowly. That is no accident. When two things push on each other, each gains exactly the momentum that the other loses by it. The things you choose to count together are called a **system**. A push on them from anything outside is an **external force**. As long as the external forces add up to zero, the total momentum cannot change. This rule is called **conservation of momentum**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Rider
  - Velocity
  - Momentum
  rows:
  - - you, 60 kg
    - −1.2 m/s
    - −72 kg·m/s
  - - friend, 80 kg
    - "+0.9 m/s"
    - "+72 kg·m/s"
  - - both
    - ""
    - "0"
  focus:
  - 3
caption: 'After the push: different speeds, opposite momenta of equal size, and a total of 0.'
```

![Values compared in marked rows](./assets/diagrams/conservation-of-momentum-picture-1.svg)

## Why it works

By Newton's third law the two forces of a push are equal in size, opposite in direction, and act for the same time. So their impulses are equal and opposite, and so are the changes in momentum: Δp_{1} = −Δp_{2}. In the sum they cancel. This holds at every moment of the contact, so you never need to know how strong the force was. In a larger system each inside force has such a partner, and only external forces are left to change the total. During a short collision, even friction has little time to deliver an impulse.

## The rule

For any system, with the same matter counted throughout, the change in the total momentum is the impulse of the net external force: Δp_{total} = J_{ext}. If the net external force is zero, the system is an **isolated system** and its total momentum is the same before and after. For two objects: m_{1}v_{1i} + m_{2}v_{2i} = m_{1}v_{1f} + m_{2}v_{2f}, with the sign of every velocity. The rule holds for each axis by itself: if the external forces have no part along x, the total along x is conserved, whatever happens along y. In a collision so brief that the impulse from outside is small beside the impulses of the collision itself, the totals right before and right after the contact are equal to a good approximation.

## How to do it

1. Name the system: list the things whose momentum you will add.
2. List the forces from outside. Do they cancel, act only along the other axis, or have too little time to matter? Then the total is conserved.
3. Choose a positive direction, and write the total momentum before, with signs.
4. Write the total after, with a letter for the unknown velocity, and set the two totals equal.
5. Solve. A negative answer means that the thing moves in the negative direction.
6. Check: what one object gained, the other must have lost.

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/conservation-of-momentum/example
title: Two gliders let go
q: Two gliders, hooked together with a squeezed spring between them, coast at +0.50 m/s along an air track, which holds them up on air so that friction hardly counts. The hook opens. The front glider, of 0.20 kg, leaves at +1.40 m/s. What is then the velocity of the rear glider, of 0.30 kg?
steps:
- do: 'System: both gliders and the spring, whose mass is small enough to leave out. The total along the track is conserved.'
  because: The spring's pushes are inside the system. The weight and the air's push act up and down and cancel.
- do: 'Before: (0.20 + 0.30) × 0.50 = +0.25 kg·m/s.'
  because: Hooked together, both have the same velocity.
- do: 'After: 0.20 × 1.40 + 0.30v = 0.28 + 0.30v.'
  because: Each glider now has its own velocity, and v stands for the unknown one.
- do: "0.28 + 0.30v = 0.25, so v = [[−0.03|0.30]] = −0.10 m/s."
  because: The two totals are equal.
a: '−0.10 m/s: the rear glider moves slowly backward'
check: The front glider gained 0.20 × (1.40 − 0.50) = +0.18 kg·m/s. The rear one changed by 0.30 × (−0.10 − 0.50) = −0.18 kg·m/s. The sum is 0.
visual:
  kind: value_rows
  params:
    headings:
    - In kg·m/s
    - Before
    - After
    rows:
    - - front
      - "+0.10"
      - "+0.28"
    - - rear
      - "+0.15"
      - −0.03
    - - total
      - "+0.25"
      - "+0.25"
    focus:
    - 3
  caption: The spring moves 0.18 kg·m/s from the rear glider to the front one. The total stays +0.25.
```

## The trap

Choosing "after" too late. Two cars lock together and then skid 20 m to a stop. Right after the crash their total momentum is what it was right before. At the end of the skid it is 0, because the road, an outside thing, has pushed on them for seconds. Take "before" and "after" close around the contact.

## Other ways to see it

```quarry-ways
- label: As transfers between accounts
  text: Give each member of the system an account. A push moves momentum out of one account and into another. Thing A gives 5 to thing B, and B gives 2 on to C. The balances change, and the sum of the three does not.
  visual:
    kind: value_rows
    params:
      headings:
      - Thing
      - Receives
      - Gives
      rows:
      - - A
        - "0"
        - "5"
      - - B
        - "5"
        - "2"
      - - C
        - "2"
        - "0"
      - - all three
        - "7"
        - "7"
      focus:
      - 4
    caption: Inside the system, all that is received was given by a member.
- label: Look for the partner
  text: A car pulls away from a red light and seems to make 12,000 kg·m/s out of nothing. The road pushed it, so the road is the partner, and the road belongs to Earth. Earth gained 12,000 kg·m/s the other way. Its mass is about 6 × 10^{24} kg, so its velocity changed by about 2 × 10^{−21} m/s, far too little to notice.
- label: With small numbers
  text: 'Two carts touch for 0.1 s. In the first half each feels 30 N from the other, in the second half 10 N. Each impulse is 30 × 0.05 + 10 × 0.05 = 2 N·s, one to the left and one to the right. Change the numbers as you like: whatever you do to one cart, you do to the other in reverse, and the sum is 0.'
```

## Common mistakes

```quarry-counter
- wrong: The two riders push equally hard, so they roll away equally fast.
  why: Forces of equal size for equal times, in opposite directions, give impulses of equal size, not velocities of equal size. The larger mass gets the smaller velocity.
  right: Their momenta are equal in size, 60 × 1.2 = 80 × 0.9.
- wrong: In a violent crash some momentum is used up in bending the metal.
  why: Bending is done by forces inside the system, and they come in pairs that cancel.
  right: Bending uses up kinetic energy. The total momentum is not touched.
```

## Tips

- If everything starts at rest, the momenta afterward must cancel. For two objects, twice the mass means half the speed.
- Draw a loop around the system. Forces that cross the loop count, and forces inside it do not.

## Reminders

```quarry-remind
- skill: Newton's third law
  text: 'If A pushes on B, then B pushes on A equally hard in the opposite direction: F_{A on B} = −F_{B on A}. The two forces act on different objects.'
- skill: Linear momentum and impulse
  text: The impulse of the net force on an object is its change in momentum, J = Δp.
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/conservation-of-momentum/ladder/rung-1-a-push-off-from-rest
  title: 'Rung 1: a push-off from rest'
  q: A 52 kg person and a 78 kg person sit at rest in two chairs that roll freely, the masses with the chairs included. They push off against each other, and the lighter one rolls away at 1.8 m/s. How fast does the other one roll?
  steps:
  - do: 'The total before is 0, so the momenta after have the same size: 52 × 1.8 = 78v.'
    because: Two momenta that add up to 0 are equal in size and opposite in direction.
  - do: v = [[93.6|78]] = 1.2 m/s.
    because: Divide by the mass of the second person.
  a: "1.2 m/s, in the opposite direction"
  check: The ratio of the masses is 2 to 3, so the ratio of the speeds must be 3 to 2, and 1.8 to 1.2 is 3 to 2.
- id: physics-1/momentum-and-collisions/conservation-of-momentum/ladder/rung-2-a-head-on-bump
  title: 'Rung 2: a head-on bump'
  q: On a level track with hardly any friction, a 3.0 kg cart moving at +4.0 m/s meets a 2.0 kg cart moving at −1.0 m/s. After the bump the first cart moves at +1.0 m/s. What is the velocity of the second?
  steps:
  - do: 'Before: 3.0 × 4.0 + 2.0 × (−1.0) = 12 − 2 = +10 kg·m/s.'
    because: The second cart comes the other way, so its momentum is negative.
  - do: 'After: 3.0 × 1.0 + 2.0v = 10, so 2.0v = 7 and v = +3.5 m/s.'
    because: The bump is inside the system of the two carts, so the total is the same.
  a: "+3.5 m/s"
  check: The first cart lost 9 kg·m/s, from 12 to 3. The second gained 9, from −2 to +7.
- id: physics-1/momentum-and-collisions/conservation-of-momentum/ladder/rung-3-one-axis-only
  title: 'Rung 3: one axis only'
  q: A 15 kg garden cart rolls freely along level ground at 2.0 m/s. A 5.0 kg bag of soil is dropped straight down into it and stays there. How fast does the cart roll then?
  steps:
  - do: Use only the horizontal axis.
    because: Along the vertical, the ground pushes up harder while it stops the bag, so the vertical total is not conserved. Along the horizontal there is no outside force worth counting.
  - do: 'Before: 15 × 2.0 + 5.0 × 0 = 30 kg·m/s.'
    because: The bag falls straight down, so it brings no horizontal momentum.
  - do: 'After: (15 + 5.0)v = 30, so v = 1.5 m/s.'
    because: The bag stays in the cart, so both move at one velocity.
  a: "1.5 m/s"
  check: The bag gained 5.0 × 1.5 = 7.5 kg·m/s, and the cart lost 15 × 0.5 = 7.5 kg·m/s.
- id: physics-1/momentum-and-collisions/conservation-of-momentum/ladder/rung-4-a-pull-from-outside
  title: 'Rung 4: a pull from outside'
  q: Two barges, of 2,000 kg and 3,000 kg, float at rest side by side. A tug pulls on the lighter one with 500 N for 8.0 s, and in that time the barges bump and rub against each other. At the end both move along the line of the pull, the lighter one forward at 1.1 m/s. How fast does the heavier one move, if the drag of the water is left out?
  steps:
  - do: J_{ext} = 500 × 8.0 = 4,000 N·s.
    because: The system is the two barges, and the tug is outside it. The bumps between the barges are inside.
  - do: The total momentum after is 0 + 4,000 = 4,000 kg·m/s.
    because: The change in the total is the external impulse.
  - do: "2,000 × 1.1 + 3,000v = 4,000, so v = [[1,800|3,000]] = 0.60 m/s."
    because: What the lighter barge does not carry, the heavier one does.
  a: "0.60 m/s, in the direction of the pull"
  check: 'The rubbing gave the heavier barge 1,800 N·s and took the same from the lighter one: 4,000 − 1,800 = 2,200 = 2,000 × 1.1.'
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/conservation-of-momentum/flash/when-is-the-total-momentum-of
  q: When is the total momentum of a system conserved?
  a: When the net external force on it is zero. The forces between its members never change the total.
- id: physics-1/momentum-and-collisions/conservation-of-momentum/flash/a-2-kg-cart-and-a
  q: A 2 kg cart and a 6 kg cart are at rest with a spring between them. The spring sends the 2 kg cart off at 9 m/s. How fast does the other move?
  a: "3 m/s the other way, because 6 × 3 = 2 × 9."
- id: physics-1/momentum-and-collisions/conservation-of-momentum/flash/why-may-you-leave-out-friction
  q: Why may you usually leave out friction during a short collision?
  a: Its impulse is force times time. In so short a time that is usually small beside the impulses of the collision itself.
```
