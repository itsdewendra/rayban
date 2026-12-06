# Modern Web Design Landing Page: Ray-Ban

A dynamic, interactive Ray-Ban editorial landing page featuring full-viewport Shery.js WebGL/gooey image transitions, synchronized GSAP typography reveals, and responsive modern CSS layout.

- **Live Deployment**: [https://itsdewendra.github.io/rayban/](https://itsdewendra.github.io/rayban/)
- **Repository**: [https://github.com/itsdewendra/rayban](https://github.com/itsdewendra/rayban)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Preview](#preview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Local Preview](#local-preview)

## Overview

This static showcase demonstrates interactive WebGL shader distortion and multi-line headline choreography on a full-bleed product hero screen. Clicking anywhere on the background canvas cycles both the distorted full-screen imagery and the stacked display headlines.

## Features

- **Full-Viewport Gooey Image Transitions**: Five high-resolution hero photographs (`assets/IMG_7564.JPG` through `assets/IMG_7568.JPG`) animated via `Shery.imageEffect` with interactive mouse and click distortions.
- **Synchronized GSAP Headline Cycling**: Three-tier display typography stacks animated smoothly with `Expo.easeInOut` easing on click.
- **Navigation Overlay**: Top header containing the Ray-Ban brand logo (`assets/raybanlogo.png`) and links (`Products`, `About`, `LUXE`, `Pricing`).
- **Editorial Right Panel**: Complementary copy block paired with Montserrat Alternates typography.

## Preview

![Landing Page Preview](./assets/preview.png)

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Markup and Styling | HTML5, CSS3 (`Montserrat Alternates` via Google Fonts) |
| Animation and 3D Effects | GSAP (`v3.12.2`), ScrollTrigger (`v3.12.2`), Three.js (`v0.155.0`), Shery.js, ControlKit |
| Scripting | Vanilla JavaScript (`script.js`) |

## Project Structure

```text
rayban/
|-- index.html          # Landing page markup and CDN script imports
|-- style.css           # Full-screen hero positioning and typography styles
|-- script.js           # Shery.js gooey shader config and GSAP text-cycle logic
`-- assets/
    |-- IMG_7564.JPG    # Hero slide 1
    |-- IMG_7565.JPG    # Hero slide 2
    |-- IMG_7566.JPG    # Hero slide 3
    |-- IMG_7567.JPG    # Hero slide 4
    |-- IMG_7568.JPG    # Hero slide 5
    |-- preview.png     # Landing page screenshot
    `-- raybanlogo.png  # Brand logo asset
```

## Local Preview

```bash
git clone https://github.com/itsdewendra/rayban.git
cd rayban
npx serve .
```
