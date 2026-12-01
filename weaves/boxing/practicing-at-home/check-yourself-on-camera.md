---
id: e0fcafa4-57dd-52ae-becf-fb85f35c9580
slug: check-yourself-on-camera
title: Check yourself on camera
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: boxing/practicing-at-home/check-yourself-on-camera
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  alone: true
  sources:
  - id: boxing-canada-manual-stance
    publisher: Boxing Canada
    title: Apprentice Coach Reference Material, version 1.4 (2016)
    url: https://www.fqbo.qc.ca/modules/publications/Apprentice%20Coach%20Manual-%20June%2020,%202016.pdf
    accessed: "2026-11-18"
  - id: mediapipe-pose-guide
    publisher: Google AI Edge
    title: Pose Landmarker
    url: https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker
    accessed: "2026-11-12"
  - id: blazepose-model-card
    publisher: Google
    title: 'Model Card: BlazePose GHUM 3D'
    url: https://storage.googleapis.com/mediapipe-assets/Model%20Card%20BlazePose%20GHUM%203D.pdf
    accessed: "2026-11-12"
---

# Check yourself on camera

## In plain words

Boxing Canada's manual has beginners check their stance in a mirror often [src:boxing-canada-manual-stance]. This course adds two tools to the mirror: a **ten-second replay** of your own camera, and an **automatic check** that runs a **pose model**, software that estimates where the points of a body are in a picture [src:mediapipe-pose-guide]. The model's guide says it estimates 33 of these points, called landmarks, on one body, each in three dimensions [src:mediapipe-pose-guide]. By default, the model looks for one pose in the picture [src:mediapipe-pose-guide]. The model's card, a document that describes it, says it is made for one person with the whole body in view, for use in a browser, on a desktop computer or on a phone [src:blazepose-model-card].

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'Top of the picture: your head inside it [src:blazepose-model-card]'
  - 'Bottom of the picture: your feet inside it [src:blazepose-model-card]'
  - 'Around you: nobody else in view [src:blazepose-model-card]'
  - 'Distance: no more than about 4 meters (14 feet) from the camera [src:blazepose-model-card]'
  - 'Your face: in good light, with nothing across it [src:blazepose-model-card]'
caption: Where to look in the picture before you use the automatic check.
```

## Why it works

The camera setup comes from the model's card, which says what the model is made for and what it is not [src:blazepose-model-card]. The card gives entertainment as the model's main intended use, and says the model is not meant for decisions that a life depends on [src:blazepose-model-card]. So the course labels its automatic check an experimental practice aid that may be wrong, and the check gives no score [src:blazepose-model-card]. The mirror and the replay need no model: you look, and you tick each check yourself against the manual's points [src:boxing-canada-manual-stance].

## The rule

Give the automatic check what its model's card says the model is made for: one person, with the whole body in view [src:blazepose-model-card]. The card says the model is not made for a head outside the frame, someone standing more than about 4 meters (14 feet) away, or more than one person in view [src:blazepose-model-card].

## How to do it

1. Stop at once if you feel pain, chest pain, dizziness or unusual breathlessness.
2. Take your stance in front of a mirror and check it against a mental checklist of its points, as Boxing Canada's manual has beginners do often [src:boxing-canada-manual-stance].
3. For the automatic check, be the one person in view, with your whole body showing [src:blazepose-model-card].
4. Stand no more than about 4 meters (14 feet) from the camera, in good light, with nothing across your face [src:blazepose-model-card].
5. Read what the automatic check shows as the reading of a model its own card does not offer for decisions a life depends on [src:blazepose-model-card].

## Worked example

```quarry-example
title: Fits the card or not
q: Read four descriptions of a camera picture. For each, say out loud whether it fits what the model's card says the model is made for. Then check your answers against the steps [src:blazepose-model-card].
steps:
- do: 'Picture one: two people are in view. Say: does not fit [src:blazepose-model-card].'
  because: The card says the model is made for one person, and with more than one person in view it follows one of them [src:blazepose-model-card].
- do: 'Picture two: one person, with the head outside the frame. Say: does not fit [src:blazepose-model-card].'
  because: The card says the model is made for the whole body in view, and not for a head out of the picture [src:blazepose-model-card].
- do: 'Picture three: one person, standing well beyond 4 meters (14 feet) from the camera. Say: does not fit [src:blazepose-model-card].'
  because: The card says the model is not made for someone farther away than about 4 meters (14 feet) [src:blazepose-model-card].
- do: 'Picture four: one person, with the whole body in view, within 4 meters (14 feet) of the camera. Say: fits [src:blazepose-model-card].'
  because: The card says the model is made for one person with the whole body in view [src:blazepose-model-card].
a: You said does not fit for the two people, the head outside the frame and the person well beyond 4 meters, and fits for the one person in full view within 4 meters [src:blazepose-model-card].
id: boxing/practicing-at-home/check-yourself-on-camera/example
```

## The trap

It is a mistake to treat the automatic check as a precise judge. In the card's own tests, a point counts as correct when it is off by less than a fifth of the torso's width in the picture [src:blazepose-model-card]. The card also says the model learned its sense of depth from data made by computer, and that its tests score positions in the flat picture, not depth [src:blazepose-model-card]. Put it right by checking your stance in the mirror against the manual's points as well [src:boxing-canada-manual-stance].

## Quick checks

```quarry-quick
- q: When more than one person is in view, how many of them does the model follow?
  a: One of them [src:blazepose-model-card].
  why: The model's card says that with more than one person in view, the model follows one of them [src:blazepose-model-card].
  cite: blazepose-model-card
  id: boxing/practicing-at-home/quick/when-more-than-one-person-is
- q: By the model's card, how far from the camera is too far?
  a: Farther than about 4 meters (14 feet) [src:blazepose-model-card].
  why: The card lists a person farther than about 4 meters (14 feet) from the camera among the cases the model is not made for [src:blazepose-model-card].
  cite: blazepose-model-card
  id: boxing/practicing-at-home/quick/by-the-model-s-card-how-far
- q: What does the model's card give as the model's main intended use?
  a: Entertainment [src:blazepose-model-card].
  why: The card gives entertainment as the model's main intended use, and it says the model is not meant for decisions on which a life depends [src:blazepose-model-card].
  cite: blazepose-model-card
  id: boxing/practicing-at-home/quick/what-does-the-model-s-card-give
```
