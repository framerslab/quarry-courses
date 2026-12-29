---
id: ce5e0d0d-9d08-51e0-843b-42219a57ca92
slug: embedded-media-captions-and-svg
title: Embedded media, captions and SVG
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/semantic-html-and-forms/embedded-media-captions-and-svg
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: whatwg-media
    publisher: WHATWG
    title: 'HTML Living Standard: Media elements (audio, video, track)'
    url: https://html.spec.whatwg.org/multipage/media.html
    accessed: "2026-12-09"
  - id: whatwg-iframe
    publisher: WHATWG
    title: 'HTML Living Standard: The iframe element'
    url: https://html.spec.whatwg.org/multipage/iframe-embed-object.html
    accessed: "2026-12-09"
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Embedded media, captions and SVG

## In plain words

HTML embeds rich media directly through figure, audio, video, iframe, and inline svg elements without plugins. Pairing video that has audio with controls and WebVTT track captions exposes native playback controls and synchronized caption tracks, giving an iframe a descriptive title names the embedded frame in the accessibility tree, and setting a viewBox with an accessible name on scalable inline SVG maps vector coordinates to the container and exposes a text name. [src:whatwg-media] [src:whatwg-iframe]

Wrap a self-contained illustration, video, or diagram with its explanation inside figure and figcaption so the caption stays linked to the media. Inside video or audio, include the controls attribute so keyboard and pointer users can play, pause, and adjust volume, list fallback source files, and attach a track element with kind="captions" (with optional srclang and label; srclang is required for subtitles) pointing to a WebVTT captions file whenever the video has speech or meaningful audio. [src:whatwg-media] [src:w3c-wcag-22]

When embedding another document with iframe, add a concise title attribute naming the embedded page, loading lazy for off-screen frames, and sandbox restrictions when hosting untrusted content. Unlike a raster bitmap stored as a fixed grid of pixels, an inline SVG draws paths and shapes from coordinates so it stays sharp at any zoom level. Set a viewBox attribute on inline svg elements that need to scale responsively, and expose informative SVGs with role img and an aria-label or child title element, or hide decorative icons with aria-hidden true. [src:whatwg-iframe] [src:w3c-wcag-22]

## Picture

```quarry-visual
caption: Wrap captioned video in figure with source files and WebVTT track captions. [src:whatwg-media]
alt: Left-to-right flowchart from figure to video and figcaption; video branches to source files and track captions.
text: Nesting source and track elements inside video while pairing the player with figcaption supplies fallbacks, synchronized captions, and visible context in one unit. [src:whatwg-media]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Fig[figure] --> Vid[video controls]
        Fig --> Cap[figcaption]
        Vid --> Src[source files]
        Vid --> Trk[track captions]
    title: Accessible media structure
  alt: Flowchart from figure branching to video controls and figcaption, with video controls branching to source files and track captions.
```

![Flowchart from figure branching to video controls and figcaption, with video controls branching to source files and track captions.](./assets/diagrams/embedded-media-captions-and-svg-picture-1.svg)

## Why it works

Videos without synchronized captions exclude deaf and hard-of-hearing visitors as well as anyone watching in a noisy or muted environment, while audio without a transcript excludes readers who cannot listen. Similarly, an iframe with no title sounds like an unlabeled box in a screen reader's frame list, and an inline SVG without viewBox cannot scale cleanly across responsive containers. [src:whatwg-media] [src:w3c-wcag-22]

## The rule

Give video and audio the controls attribute, attach WebVTT track captions to video with speech or meaningful audio, put a descriptive title on every iframe, and define viewBox on scalable inline SVG plus either role img with an accessible name or aria-hidden true for decorative icons. [src:whatwg-media] [src:whatwg-iframe] [src:w3c-wcag-22]

## How to do it

1. Wrap media and its caption in figure and figcaption so their association stays explicit in the DOM. [src:whatwg-media]
2. Add controls, source elements with MIME types, and a track kind="captions" element to video with speech or meaningful audio. [src:whatwg-media] [src:w3c-wcag-22]
3. Set title on every iframe, add loading="lazy" for off-screen frames, and add sandbox when the embedded origin is untrusted. [src:whatwg-iframe]
4. Include viewBox on scalable inline svg elements; add role img and aria-label for informative diagrams, or aria-hidden true for decorative icons beside visible text. [src:w3c-wcag-22]

## Worked example

```quarry-example
- id: html-and-css/semantic-html-and-forms/embedded-media-captions-and-svg/captioned-video-and-svg
  title: Captioned video figure, titled iframe, and accessible inline SVG
  code: |-
    <figure>
      <video controls width="640" height="360" poster="/media/buoy-poster.jpg">
        <source src="/media/buoy-check.mp4" type="video/mp4">
        <track kind="captions" src="/media/buoy-en.vtt" srclang="en" label="English" default>
        <p>Download the <a href="/media/buoy-check.mp4">buoy inspection video</a>.</p>
      </video>
      <figcaption>Morning sensor check at North Harbor buoy.</figcaption>
    </figure>

    <iframe title="North Harbor interactive tide map"
            src="https://maps.example.org/harbor"
            width="600" height="320" loading="lazy"
            sandbox="allow-scripts allow-same-origin"></iframe>

    <svg viewBox="0 0 120 40" width="120" height="40"
         role="img" aria-label="Steady wind arrow pointing east">
      <line x1="10" y1="20" x2="96" y2="20" stroke="currentColor" stroke-width="4"/>
      <polygon points="96,12 112,20 96,28" fill="currentColor"/>
    </svg>
  stdin: ""
  output: |-
    Video: requests native player controls and marks the English captions track as default (track availability and user preferences affect whether captions display)
    Iframe: titled, lazy-loading sandboxed frame named "North Harbor interactive tide map"
    SVG: scalable 120x40 vector graphic with a viewBox exposed as img "Steady wind arrow pointing east"
  text: The video requests native playback controls, provides a fallback download link, and marks the English WebVTT captions track as default (whether captions are enabled depends on track availability and user preferences); the iframe declares a title, lazy loading, and a sandbox policy; and the named inline SVG uses a viewBox to scale cleanly while inheriting text color through currentColor. [src:whatwg-media] [src:whatwg-iframe]
```

## Trace

```quarry-trace
caption: Trace browser behavior across four embedded media configurations. [src:whatwg-media] [src:whatwg-iframe]
columns:
- Media element
- Attributes used in this example
- Result when present
rows:
- cells:
  - video with track
  - kind="captions" (srclang optional; required for subtitles)
  - Makes synchronized cues available
  text: A valid captions track (kind="captions", where srclang is optional for captions and required for subtitles) makes synchronized WebVTT cues available; offering a caption toggle depends on the browser or player controls. [src:whatwg-media]
- cells:
  - audio element
  - controls
  - Keyboard-playable audio; pair with a separate text transcript
  text: The controls attribute exposes native playback controls; an adjacent or linked transcript provides a text version of the spoken content for readers who do not listen to the audio. [src:w3c-wcag-22]
- cells:
  - iframe embed
  - title + sandbox
  - Named frame with restricted capabilities
  text: Identifies the frame in assistive tech and limits embedded privileges. [src:whatwg-iframe]
- cells:
  - inline svg
  - viewBox + role img + aria-label
  - Maps coordinates into rendered viewport and announces one name
  text: The viewBox attribute maps SVG coordinates into the rendered viewport, whose dimensions come from the SVG sizing attributes or CSS. [src:w3c-wcag-22]
```

## The trap

Autoplaying video with sound surprises visitors, disrupts screen reader speech, and is blocked by modern browsers unless muted. Never rely on autoplay without controls, and never omit viewBox on an inline SVG expecting width and height alone to scale its internal shapes: without viewBox, changing the rendered width clips the drawing instead of scaling it. [src:whatwg-media] [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/embedded-media-captions-and-svg/qc-track-captions
  q: Which element and kind value attach synchronized WebVTT captions inside a video element?
  a: A track element with kind="captions" and src pointing to a WebVTT file (label and srclang are optional for captions, while srclang is required for subtitles).
  why: The HTML media specification defines track with kind captions for transcription of dialogue and sound effects rendered over video.
  cite: whatwg-media
- id: html-and-css/semantic-html-and-forms/embedded-media-captions-and-svg/qc-svg-decorative
  q: A small inline SVG star icon sits right next to the visible button label Save favorite. How should you expose that icon to screen readers?
  a: Hide the decorative icon with aria-hidden="true" so the button reads as Save favorite.
  why: When visible text already names the control, hiding the accompanying icon prevents duplicate or noisy announcements.
  cite: w3c-wcag-22
```
