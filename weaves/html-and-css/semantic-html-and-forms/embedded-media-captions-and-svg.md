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
  - id: webdev-audio-video
    publisher: Google
    title: 'Learn HTML: Audio and video'
    url: https://web.dev/learn/html/audio-video
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: wai-captions
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Making Audio and Video Media Accessible: Captions/Subtitles'
    url: https://www.w3.org/WAI/media/av/captions/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: wai-transcripts
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Making Audio and Video Media Accessible: Transcripts'
    url: https://www.w3.org/WAI/media/av/transcripts/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: mdn-iframe
    publisher: Mozilla
    title: 'MDN Web Docs: <iframe> HTML inline frame element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-figure
    publisher: Mozilla
    title: 'MDN Web Docs: <figure> HTML figure with optional caption element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/figure
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-svg-in-html
    publisher: Mozilla
    title: 'MDN Web Docs: SVG in HTML introduction'
    url: https://developer.mozilla.org/en-US/docs/Web/SVG/Guides/SVG_in_HTML
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-svg-positions
    publisher: Mozilla
    title: 'MDN Web Docs, SVG from scratch: Positions'
    url: https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorials/SVG_from_scratch/Positions
    accessed: "2026-12-25"
    license: CC BY-SA 2.5
  - id: svg2-coords
    publisher: World Wide Web Consortium (W3C)
    title: 'Scalable Vector Graphics (SVG) 2: Coordinate Systems, Transformations and Units'
    url: https://www.w3.org/TR/SVG2/coords.html#ViewBoxAttribute
    accessed: "2026-12-24"
    license: W3C Software and Document License
    section: The viewBox attribute
  - id: mdn-img-role
    publisher: Mozilla
    title: 'MDN Web Docs: ARIA: img role'
    url: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/img_role
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-aria-hidden
    publisher: Mozilla
    title: 'MDN Web Docs: ARIA: aria-hidden attribute'
    url: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-vector-graphics
    publisher: Mozilla
    title: 'MDN Learn web development: Including vector graphics in HTML'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Including_vector_graphics_in_HTML
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-autoplay
    publisher: Mozilla
    title: 'MDN Web Docs: Autoplay guide for media and Web Audio APIs'
    url: https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: wcag-audio-control
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Understanding Success Criterion 1.4.2: Audio Control'
    url: https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html
    accessed: "2026-12-24"
    license: W3C Software and Document License
---

# Embedded media, captions and SVG

## In plain words

HTML embeds rich media directly through audio, video, iframe, and inline svg elements. Pairing video that has audio with controls and WebVTT track captions exposes native playback controls and synchronized caption tracks, giving an iframe a descriptive title names the embedded frame in the accessibility tree, and setting a viewBox with an accessible name on scalable inline SVG maps vector coordinates to the container and exposes a text name. [src:webdev-audio-video] [src:mdn-iframe] [src:mdn-svg-in-html]

Wrap a self-contained illustration, video, or diagram with its explanation inside figure and figcaption so the caption stays linked to the media. [src:mdn-figure] Inside video or audio, include the controls attribute so visitors can play, pause, and seek, list fallback source files, and attach a track element with kind="captions" (with optional srclang and label; srclang is required for subtitles) pointing to a WebVTT captions file whenever the video has speech or meaningful audio. [src:webdev-audio-video] [src:whatwg-media] [src:wai-captions]

An iframe embeds another document: its title attribute names the frame for assistive technology, loading="lazy" asks the browser to put off a frame that is far off screen, and sandbox restricts what untrusted content may do. [src:mdn-iframe] [src:whatwg-iframe] Unlike a raster bitmap stored as a fixed grid of pixels, an inline SVG draws paths and shapes from coordinates so it stays sharp at any zoom level. [src:mdn-vector-graphics] Set a viewBox attribute on inline svg elements that need to scale responsively, [src:svg2-coords] and expose informative SVGs with role img and an aria-label or child title element, or hide decorative icons with aria-hidden true. [src:mdn-img-role] [src:mdn-svg-in-html] [src:mdn-aria-hidden]

## Picture

```quarry-visual
caption: Wrap captioned video in figure with source files and WebVTT track captions. [src:mdn-figure] [src:webdev-audio-video]
alt: Left-to-right flowchart from figure to video and figcaption; video branches to source files and track captions.
text: Nesting source and track elements inside video while pairing the player with figcaption supplies fallbacks, synchronized captions, and visible context in one unit. [src:webdev-audio-video] [src:wai-captions] [src:mdn-figure]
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

Videos without synchronized captions exclude deaf and hard-of-hearing visitors as well as anyone watching in a noisy or muted environment, while audio without a transcript excludes readers who cannot listen. [src:whatwg-media] [src:wai-captions] [src:wai-transcripts] Similarly, an iframe with no title leaves a screen reader user to open the frame to learn what it holds, and an inline SVG drawn in fixed coordinates does not scale with its container unless it has a viewBox. [src:mdn-iframe] [src:svg2-coords] [src:mdn-svg-positions]

## The rule

Give video and audio the controls attribute, attach WebVTT track captions to video with speech or meaningful audio, [src:webdev-audio-video] [src:wai-captions] put a descriptive title on every iframe, [src:mdn-iframe] and define viewBox on scalable inline SVG plus either role img with an accessible name or aria-hidden true for decorative icons. [src:svg2-coords] [src:mdn-img-role] [src:mdn-aria-hidden]

## How to do it

1. Put the player and its figcaption in one figure, and use the caption for what the picture does not say by itself, such as where and when it was recorded. [src:mdn-figure]
2. Give each source element its MIME type, so the browser can skip a format it cannot play, then add the captions track. [src:webdev-audio-video] [src:whatwg-media]
3. Name each iframe with a title. For content you do not control, start with an empty sandbox attribute, which applies every restriction, and add back only the permissions the page needs, such as allow-scripts. [src:mdn-iframe] [src:whatwg-iframe]
4. Ask what an inline svg tells the reader: when the text around it does not say the same, add role img and an aria-label; when visible text already does, hide the svg with aria-hidden true. [src:mdn-img-role] [src:mdn-aria-hidden]

## Worked example

```quarry-example
- id: html-and-css/semantic-html-and-forms/embedded-media-captions-and-svg/captioned-video-and-svg
  title: Captioned video figure, titled iframe, and accessible inline SVG
  code: |-
    <figure>
      <video controls width="640" height="360" poster="/media/buoy-poster.jpg">
        <source src="/media/buoy-check.mp4" type="video/mp4">
        <track kind="captions" src="/media/buoy-en.vtt" srclang="en" label="English" default>
      </video>
      <figcaption>
        Morning sensor check at North Harbor buoy.
        <a href="/media/buoy-check.mp4">Buoy inspection video (MP4 file)</a>
      </figcaption>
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
  text: The video requests native playback controls and marks the English WebVTT captions track as default (whether captions are enabled depends on track availability and user preferences); a link to the video file in the figcaption serves visitors whose browser cannot play the file; the iframe declares a title, lazy loading, and a sandbox policy (a page from your own origin must not get both allow-scripts and allow-same-origin, because it could then remove the sandbox [src:mdn-iframe]); and the named inline SVG uses a viewBox to scale cleanly while inheriting text color through currentColor.
```

## Trace

```quarry-trace
caption: Trace browser behavior across four embedded media configurations.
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
  - Audio the visitor can play and pause; pair with a separate text transcript
  text: The controls attribute exposes native playback controls; an adjacent or linked transcript provides a text version of the spoken content for readers who do not listen to the audio. [src:whatwg-media] [src:wai-transcripts]
- cells:
  - iframe embed
  - title + sandbox
  - Named frame with restricted capabilities
  text: The title helps a listener decide whether to enter the frame. The sandbox matters most when the framed page comes from someone you do not control. [src:mdn-iframe]
- cells:
  - inline svg
  - viewBox + role img + aria-label
  - Maps coordinates into rendered viewport and announces one name
  text: The viewBox attribute maps SVG coordinates into the rendered viewport, whose dimensions come from the SVG sizing attributes or CSS. [src:svg2-coords]
```

## The trap

Autoplaying video with sound surprises visitors, disrupts screen reader speech, and is usually blocked by modern browsers unless muted. [src:mdn-autoplay] [src:wcag-audio-control] Never rely on autoplay without controls, and never omit viewBox on an inline SVG expecting width and height alone to scale its internal shapes: without viewBox, one SVG unit stays equal to one CSS pixel, so changing the rendered width does not scale shapes drawn in plain coordinates. [src:webdev-audio-video] [src:mdn-svg-positions]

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
  cite: mdn-aria-hidden
```
