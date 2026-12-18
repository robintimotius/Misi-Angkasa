<p align="center">
  <img src="docs/images/banner.png" alt="Misi Angkasa banner" width="100%">
</p>

<h1 align="center">Misi Angkasa</h1>

<p align="center">
  An Indonesian interactive web game featuring four small missions to explore the galaxy.
</p>

<p align="center">
  <a href="https://robintimotius.github.io/Misi-Angkasa/"><strong>GitHub Pages Demo</strong></a>
  ·
  <a href="https://github.com/robintimotius/Misi-Angkasa">Repository</a>
  ·
  <a href="README.md">Bahasa Indonesia</a>
</p>

> The demo link becomes active after GitHub Pages is enabled from the `main` branch root folder and publishing finishes. See [docs/deployment.md](docs/deployment.md).

## About

**Misi Angkasa** is an interactive web experience by Grey. Players catch stars, take an astronaut test, explore a 3D galaxy, launch a rocket, and unlock a secret mission to earn the Galaxy Explorer badge.

## Features

- **Mission 1:** Catch 6 moving stars to fuel the rocket.
- **Mission 2:** An astronaut test with no wrong answers and 3 possible astronaut types.
- **Mission 3:** An explorable Three.js 3D galaxy with 5 mysterious planets.
- **Mission 4:** Hold the launch button to charge the rocket engine.
- **Secret Mission:** Claim the hidden Galaxy Explorer badge.
- Synthesized WebAudio sound effects, background music, and space-themed animation throughout.

![Misi Angkasa home screen](docs/images/screenshot-home.png)

![The 3D galaxy with five planets in Mission 3](docs/images/screenshot-gameplay.png)

## Tech Stack

- HTML5, CSS3, and vanilla JavaScript, with no framework or build step.
- [Three.js](https://threejs.org/) r128 vendored locally in `assets/vendor/` for the 3D galaxy.
- WebAudio for sound effects and ambience.
- [Google Fonts](https://fonts.google.com/) for typography.
- GitHub Pages for static hosting.

Mission 3 requires a WebGL-capable browser. An internet connection is required to load Google Fonts; Three.js is vendored locally.

## Run Locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/>.

## Credits and License

Created by **Grey** ([@robintimotius](https://github.com/robintimotius)). 3D galaxy powered by [Three.js](https://threejs.org/); typography by [Google Fonts](https://fonts.google.com/).

> **Warning:** The MIT License in this repository covers **only Grey's original code, text, and design**. It does **not** cover the animal meme images, music, Three.js, Google Fonts, or any other third-party material. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
