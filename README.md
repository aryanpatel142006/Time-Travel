<div align="center">

# Time Travel

<h3>Type a year. Fall through a tunnel. Arrive.</h3>

<p>A sci-fi time machine in the browser, with a neon tunnel rendered live on your GPU.</p>

<p>
<a href="https://time-travel-zeta.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Launch%20it-1f6feb?style=for-the-badge" alt="Launch it" height="36"></a>
</p>

<p>
<img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/WebGPU-005a9c?style=flat-square&logo=webgpu&logoColor=white" alt="WebGPU">
<img src="https://img.shields.io/badge/TypeGPU-7c3aed?style=flat-square" alt="TypeGPU">
<img src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
<img src="https://img.shields.io/badge/GSAP-0ae448?style=flat-square&logo=gsap&logoColor=black" alt="GSAP">
<img src="https://img.shields.io/badge/Tailwind_CSS-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
</p>

<a href="https://time-travel-zeta.vercel.app"><img src="docs/images/preview.gif" width="80%" alt="The time machine: control panel, title, tunnel and a jump to 1985"></a>

<sub>
<a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
<a href="#run-it">Run it</a> &nbsp;·&nbsp;
<a href="#credits">Credits</a>
</sub>

</div>

<br>


> **Use Chrome, Edge or another Chromium browser.** The tunnel needs WebGPU. The page is designed for dark mode.

## What it does

- **Jump to any year.** Enter a destination and the counter runs to it while the tunnel stretches into warp speed. Longer
  trips take longer, and the view eases back to normal when you land.
- **Tune the machine.** Sliders change the tunnel's depth, strips, zoom, camera position and color while it runs.
- **Break the reality barrier.** Hover over the warning text and the words fall down with real physics.
- **Glitchy sci-fi interface.** A waving ASCII title, shuffling pixel type and a fuzzy 404 sign.

## Screenshots

| Mid-jump | Arrived in 1985 |
|---|---|
| ![The tunnel stretched into warp speed while the year counts down](docs/images/warp.webp) | ![The counter reading 1,985 above the neon tunnel](docs/images/arrive.webp) |
| **The reality barrier** | **Destination controls** |
| ![Warning text: reality barrier unstable, do not cross](docs/images/barrier.webp) | ![Year button, destination input and glowing counter](docs/images/controls.webp) |

## How it works

![Typing a year sets the trip length, snaps the dolly zoom, then eases back on arrival](docs/images/how-it-works.svg)

The tunnel is a raymarched fragment shader written in TypeScript. TypeGPU compiles it to WGSL, and uniforms carry the
slider values to the GPU each time they change. The jump animation drives one of those uniforms, the dolly zoom: it drops to 0.01 when
the trip starts and eases back to 1 on arrival.

## Run it

Needs Node.js 20.19+ or 22.12+ and a browser with WebGPU.

```bash
git clone https://github.com/aryanpatel142006/Time-Travel.git
cd Time-Travel
npm install
npm run dev        # http://localhost:5173
```

## Tech stack

| | |
|---|---|
| **App** | React 19, TypeScript, Vite, Tailwind CSS |
| **Tunnel** | TypeGPU on WebGPU |
| **Text effects** | three.js (ASCII title), Matter.js (falling words), GSAP (shuffle), Motion (counter) |
| **Hosting** | Vercel |

## Credits

The tunnel shader builds on a TypeGPU example, and the text effects are adapted from React Bits components. Licensed under
the Apache License 2.0.
