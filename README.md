# Awesome Motion Graphics

> A catalog of tools, libraries, and resources for motion graphics, 2D animation, and drawing.

## Contents

- [Desktop Software](#desktop-software)
  - [Open Source & Free](#open-source--free)
  - [Commercial & Professional](#commercial--professional)
- [Web-Based Tools](#web-based-tools)
- [JavaScript Libraries](#javascript-libraries)
- [Python Libraries](#python-libraries)
- [Animation Formats & Runtimes](#animation-formats--runtimes)
- [Production Tools](#production-tools)
- [Learning Resources](#learning-resources)
- [Communities](#communities)

---

## Desktop Software

### Open Source & Free

#### [Blender](https://www.blender.org/) | [GitHub](https://github.com/blender/blender)

3D creation suite with 2D animation via Grease Pencil.

- Grease Pencil: 2D strokes in 3D space with modifier stack
- Geometry Nodes for procedural animation
- Render engines: Cycles, EEVEE
- Compositor, video sequence editor, motion tracking
- Python API
- Export: MP4, AVI, MOV, image sequences, FBX, OBJ, glTF

**License:** GPL v3

**Platforms:** Windows, macOS, Linux

---

#### [Synfig Studio](https://www.synfig.org/) | [GitHub](https://github.com/synfig/synfig)

2D animation software with vector tweening and cutout animation.

- Vector morphing with automatic inbetween calculation
- Bone/skeleton system for cutout animation
- Skeleton Distortion layer for mesh-based deformation
- 50+ layer types
- Parameter linking via mathematical expressions
- Export: video, image sequences, SVG

**License:** GPL v3

**Platforms:** Windows, macOS, Linux

---

#### [OpenToonz](https://opentoonz.github.io/e/) | [GitHub](https://github.com/opentoonz/opentoonz)

2D animation software based on Toonz, used by Studio Ghibli.

- Full production pipeline: scanning, ink & paint, composition
- GTS scanning tool by Studio Ghibli
- Xsheet and timeline interfaces
- Raster and vector support
- Node-tree effects compositing
- Sound synchronization
- Effects SDK for plugins
- Export: TGA sequences, AVI, MP4

**License:** Modified BSD

**Platforms:** Windows, macOS, Linux

---

#### [Krita](https://krita.org/) | [GitHub](https://github.com/KDE/krita)

Painting application with frame-by-frame animation.

- Frame-by-frame raster animation with timeline
- Onion skinning with configurable visibility
- Brush engine with pressure-sensitive tablet support
- Multiple layers with audio support
- Blend modes, masks
- Export: PNG, JPEG, GIF, MP4, AVI, WebM, KRA

**License:** GPL v3

**Platforms:** Windows, macOS, Linux, ChromeOS, Android

---

#### [Pencil2D](https://www.pencil2d.org/) | [GitHub](https://github.com/pencil2d/pencil)

Hand-drawn animation software with raster and vector support.

- Frame-by-frame animation with bitmap and vector layers
- Onion skinning
- Pressure-sensitive tablet support
- Audio synchronization
- Export: GIF, MP4, AVI, image sequences, PNG

**License:** GPL v2

**Platforms:** Windows, macOS, Linux, FreeBSD

---

#### [Glaxnimate](https://glaxnimate.mattbas.org/) | [GitHub](https://github.com/KDE/glaxnimate)

Vector animation and motion design application, focused on Lottie and SVG output.

- Tweening and keyframe animation
- Precompositions and time remapping
- Shape layers and gradients
- Lottie and SVG export
- Python scripting
- Export: Lottie (JSON), SVG, PNG, GIF, video

**License:** GPL v3

**Platforms:** Windows, macOS, Linux

---

#### [Friction](https://github.com/rubienr/friction)

Cross-platform 2D animation software.

- Timeline-based animation
- Vector and raster support
- Keyframe animation
- Export: video, image sequences

**License:** Open-source

**Platforms:** Windows, macOS, Linux

---

### Commercial & Professional

#### [Adobe After Effects](https://www.adobe.com/products/aftereffects.html)

Motion graphics and compositing software.

- Layer-based compositing in 2D/3D space
- Graph editor for keyframe interpolation
- Puppet tool for mesh-based deformation
- Shape layers with vector paths and modifiers
- JavaScript expressions for animation automation
- 3D camera tracker, motion tracking
- Adobe CC integration
- Export: MP4, MOV, ProRes, image sequences, JSON (Lottie)

**License:** Subscription

**Platforms:** Windows, macOS

---

#### [Adobe Animate](https://www.adobe.com/products/animate.html)

2D timeline animation software, formerly Flash Professional.

- Symbol-based reusable assets
- HTML5 Canvas, WebGL, SVG export
- ActionScript 3.0 and JavaScript support
- Bone tool for character rigging
- Camera tool for multiplane effects
- Export: SWF, HTML5 Canvas, video, sprite sheets

**License:** Subscription

**Platforms:** Windows, macOS

---

#### [Toon Boom Harmony](https://www.toonboom.com/products/harmony)

Professional 2D animation software.

- Deformation rig system: bones, curves, envelopes
- Multiplane camera for depth compositing
- Hybrid bitmap and vector drawing
- Peg-based animation
- Node-based compositing
- Lip-sync automation
- Export: video, image sequences, XML, FBX, Alembic

**License:** Subscription

**Platforms:** Windows, macOS

---

#### [TVPaint](https://www.tvpaint.com/)

Professional bitmap-based 2D animation software.

- Bitmap-based animation with layers
- Drawing tools for traditional animation
- Compositing and effects
- Multi-format export

**License:** One-time purchase

**Platforms:** Windows, macOS, Linux

---

#### [Moho (Anime Studio)](https://moho.lostmarble.com/)

Rigged 2D character animation software.

- Smart Bones system
- Vector drawing tools
- Combined frame-by-frame and rigged timeline
- Bone rigging with IK/FK switching
- Physics simulation
- Export: video, image sequences, PSD, PNG sequences

**License:** One-time purchase

**Platforms:** Windows, macOS

---

#### [CelAction2D](https://www.celaction.com/)

2D puppet/skeleton animation software for TV, film, and advertising.

- Puppet profile animation
- Auto-motion for walk cycles
- Timeline editing
- SWF export for web and mobile
- Multiple camera views
- Export: video, SWF, image sequences

**License:** Subscription

**Platforms:** Windows

---

#### [Clip Studio Paint EX](https://www.clipstudio.net/)

Digital art software with professional 2D animation features.

- Timeline-based animation with animation folders
- Frame-by-frame drawing with onion skinning
- Light table feature for adjacent frame reference
- Layer management within animation folders
- Export: video, image sequences, animated GIF

**License:** One-time purchase (EX version includes animation)

**Platforms:** Windows, macOS, iPad

---

#### [DaVinci Resolve Fusion](https://www.blackmagicdesign.com/products/davinciresolve)

Node-based compositing and motion graphics.

- Node-based workflow
- 3D workspace with cameras, lights, geometry
- Particle systems
- Motion tracking
- Keying tools
- Integration with DaVinci Resolve
- Export: all DaVinci Resolve output formats

**License:** Free version available; Studio version one-time purchase

**Platforms:** Windows, macOS, Linux

---

#### [Rive](https://rive.app/) | [GitHub](https://github.com/rive-app/rive)

Interactive animation tool for UI/UX.

- State machine system
- Real-time collaboration
- Vector-based animation with bones and constraints
- Runtimes: Flutter, React, iOS, Android, Web, C++, Unity, Unreal
- File format: .riv
- Does not export to video formats

**License:** Free for individuals; paid team features

**Platforms:** Web (editor), runtime SDKs

---

#### [RoughAnimator](https://roughanimator.com/)

Hand-drawn animation software for desktop and mobile.

- Frame-by-frame hand-drawn animation
- Timeline with layer support
- Audio import and lip-sync
- Onion skinning
- Export: video, animated GIF

**License:** One-time purchase

**Platforms:** Windows, macOS, Linux, Android, iOS

---

### Web-Based Tools

#### [Wick Editor](https://www.wickeditor.com/) | [GitHub](https://github.com/Wicklet-Collective/Wick-Editor)

Free, open-source web-based animation and game creation tool.

- Timeline-based animation
- Vector drawing tools
- Code editor for interactivity
- Export: video, GIF, interactive web project

**License:** MIT

**Platforms:** Web browser

---

#### [SVGator](https://www.svgator.com/)

No-code SVG animation platform.

- Browser-based SVG animation
- Timeline with keyframes
- Morph, transform, opacity animations
- Custom easing functions
- Interactivity: hover, click, scroll triggers
- Export: animated SVG, MP4, GIF

**License:** Free tier available; paid plans for more exports

**Platforms:** Web browser

---

#### [Animaker](https://www.animaker.com/)

Cloud-based 2D animation and video creation platform.

- Drag-and-drop animation
- Character builder with lip-sync
- Pre-built templates and assets
- Export: MP4, GIF

**License:** Free tier available; paid plans

**Platforms:** Web browser

---

#### [Vyond](https://www.vyond.com/)

Cloud-based animation platform for business and education.

- Character and scene library
- Automatic lip-sync
- Data-driven animation
- Export: MP4, GIF

**License:** Subscription

**Platforms:** Web browser

---

## JavaScript Libraries

#### [GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/) | [GitHub](https://github.com/greensock/GSAP)

JavaScript animation library with timeline control.

- Tween and timeline API
- Plugins: ScrollTrigger, DrawSVG, MorphSVG, SplitText, MotionPath
- Supports CSS, SVG, canvas, WebGL, generic objects
- Framework-agnostic

**License:** Standard (MIT); Club GreenSock for bonus plugins

---

#### [Anime.js](https://animejs.com/) | [GitHub](https://github.com/juliangarnier/anime/)

Lightweight JavaScript animation library.

- Animate CSS, SVG, DOM attributes, JavaScript objects
- Keyframe-based animation with timeline
- Staggering and easing functions
- No dependencies

**License:** MIT

---

#### [Mo.js](https://mojs.github.io/) | [GitHub](https://github.com/mojs/mojs)

Motion graphics toolkit for declarative animations.

- Declarative API for shapes, curves, timelines
- Built-in shapes: circle, rectangle, polygon, line, equal, cross, zigzag
- Easing functions and playback controls
- SVG and HTML animation support

**License:** MIT

---

#### [Lottie-Web (Bodymovin)](https://airbnb.design/lottie/) | [GitHub](https://github.com/airbnb/lottie-web)

Render After Effects animations as JSON.

- After Effects plugin exports animations to JSON
- Renders on web, iOS, Android
- Supports shapes, images, text, masks, mattes
- Runtimes: JavaScript, iOS, Android, React Native, Flutter, Windows

**License:** Apache 2.0

---

#### [p5.js](https://p5js.org/) | [GitHub](https://github.com/processing/p5.js)

Library for creative coding and generative art.

- Drawing primitives
- Animation via draw() loop
- Color modes: RGB, HSB, grayscale
- Support for images, video, audio, typography
- WebAPI integrations

**License:** LGPL 2.1

---

#### [Motion Canvas](https://motioncanvas.io/) | [GitHub](https://github.com/motion-canvas/motion-canvas)

Programmatic animation library for creating animated videos.

- TypeScript-based animation with generator functions
- Timeline with visual preview
- Scene-based animation system
- Export: video, image sequences, SVG
- Built-in effects and transitions

**License:** MIT

---

## Python Libraries

#### [Manim (Community)](https://www.manim.community/) | [GitHub](https://github.com/manimCommunity/manim)

Animation engine for mathematical animations.

- Scene-based animation with Python classes
- Mathematical objects: shapes, graphs, equations
- Command-line rendering
- Jupyter integration
- Docker support
- Export: MP4, MOV, GIF

**Install:** `pip install manim`

**License:** MIT

---

#### [Manim (3b1b)](https://github.com/3b1b/manim)

Original Manim by Grant Sanderson.

- OpenGL rendering via ManimGL variant
- Interactive real-time preview
- Custom scenes, camera controls, shaders

**Install:** `pip install manimgl`

**License:** MIT

---

#### [MoviePy](https://zulko.github.io/moviepy/) | [GitHub](https://github.com/Zulko/moviepy)

Python library for video editing and animation.

- Video operations: cut, concatenate, compose
- Title insertion
- Audio processing
- Programmatic animation
- Works with NumPy arrays

**Install:** `pip install moviepy`

**License:** MIT

---

## Animation Formats & Runtimes

#### [Lottie](https://lottiefiles.com/) | [GitHub](https://github.com/airbnb/lottie)

JSON-based animation format.

- Export: After Effects via Bodymovin
- Runtimes: JavaScript, iOS, Android, React Native, Flutter, Windows, Web, Qt
- Supports: shapes, fills, strokes, gradients, masks, mattes, images, text

**License:** Apache 2.0

---

#### [Rive Format (.riv)](https://rive.app/) | [GitHub](https://github.com/rive-app/rive)

Binary animation format with state machines.

- Runtimes: Flutter, React, iOS, Android, Web, C++, Unity, Unreal
- Supports: vectors, bones, constraints, state machines, input triggers
- Editor: web-based

**License:** Free for individuals; paid team features

---

#### [SVG SMIL / CSS Animations](https://developer.mozilla.org/en-US/docs/Web/SVG/SVG_animation_with_SMIL)

Native browser animation standards.

- SVG SMIL: `<animate>`, `<animateTransform>`, `<animateMotion>`
- CSS: `@keyframes`, `transition`, `animation`

---

#### [Spine](https://esotericsoftware.com/)

2D skeletal animation for games.

- Bone-based animation with IK
- Mesh deformation
- Animation state machine
- Export: JSON or binary with atlas
- Runtimes: C, C++, C#, Java, Lua, JavaScript, Python, Unity, Unreal

**License:** Commercial

---

## Production Tools

#### [Natron](https://natrongithub.github.io/) | [GitHub](https://github.com/MrKepzie/Natron)

Node-based compositing software.

- Node-based compositing
- 2D effects: blur, color correction, keying, tracking
- Keyframe animation
- OpenFX plugin support
- Export: EXR, DPX, TIFF, PNG, video

**License:** GPL v2

**Platforms:** Windows, macOS, Linux

---

#### [Cavalry](https://cavalry.scenegroup.co/)

2D animation for motion graphics and data-driven animation.

- Procedural animation engine
- Data import: CSV, JSON, live feeds
- Vector drawing and text tools
- Physics simulation
- Real-time playback
- Export: image sequences, video

**License:** Free version available; paid Pro tier

**Platforms:** Windows, macOS

---

#### [ClearFrame WebM Alpha Checker](https://bgrm.video/en/webm-alpha-checker?utm_source=motion_graphic&utm_medium=community&utm_campaign=alpha_check)

Inspect a rendered WebM overlay before handing it to an editor.

- Check sampled frames for transparent pixels locally
- Preview against contrasting backgrounds to spot a flattened black matte
- Sampling does not certify every frame

**License:** Proprietary, free to use without an account

**Platforms:** Web browser

---

## Learning Resources

### Official Documentation

- **[Blender Grease Pencil Manual](https://docs.blender.org/manual/en/latest/grease_pencil/)**
- **[Synfig User Manual](https://synfig.readthedocs.io/)**
- **[OpenToonz How-To Guides](https://opentoonz.github.io/e/howto/)**
- **[Krita Animation Manual](https://docs.krita.org/en/user_manual/animation.html)**
- **[GSAP Learning Center](https://greensock.com/learning/)**
- **[Manim Community Docs](https://docs.manim.community/)**
- **[Lottie Documentation](https://airbnb.io/lottie/)**

### Books

- **[The Animator's Survival Kit](https://www.amazon.com/Animators-Survival-Kit-Manual-Methods-Animation/dp/0571202284)** by Richard Williams
- **[Timing for Animation](https://www.amazon.com/Timing-Animation-Focal-Visual-Effects/dp/0240807863)** by Harold Whitaker and John Halas

---

## Communities

- **[r/motiondesign](https://www.reddit.com/r/motiondesign/)**
- **[r/animation](https://www.reddit.com/r/animation/)**
- **[Blender Artists Forum](https://artists.blender.org/)**
- **[Krita Artists Forum](https://krita-artists.org/)**
- **[Synfig Forum](https://synfig.org/forum/)**
- **[OpenToonz Discord](https://discord.gg/opentoonz)**
- **[GSAP Forums](https://greensock.com/forums/)**
- **[CGSociety](https://cgsociety.org/)**

---

## Contributing

Contributions are welcome. When adding entries, please include:

- Name and link to the official project or repository
- Description of what the tool does
- Supported platforms and licensing

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Dedicated to the public domain under CC0 1.0 Universal.
