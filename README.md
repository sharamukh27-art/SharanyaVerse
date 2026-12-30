<div align="center">

<a href="https://sharamukh27-art.github.io/SharanyaVerse/"><img src="screenshots/intro.webp" alt="A bouncing dot knocks the name SHARANYA into place, it flips to PORTFOLIO, and a portrait forms from thousands of dots" width="100%"></a>

# SharanyaVerse

**The portfolio of Sharanya Mukherjee: software developer in AI, security and full-stack.**<br>
Eleven projects, five of them playable. Attack a network, open a door for two, or type into the terminal.

### [Open the live site](https://sharamukh27-art.github.io/SharanyaVerse/)

[LinkedIn](https://www.linkedin.com/in/sharanya-mukherjee-535896326) · [GitHub](https://github.com/sharamukh27-art) · [sharamukh27@gmail.com](mailto:sharamukh27@gmail.com)

![JavaScript](https://img.shields.io/badge/JavaScript-no%20framework-f3efa0?style=flat-square&labelColor=050606)
![WebGL](https://img.shields.io/badge/WebGL-custom%20shaders-8fd3ff?style=flat-square&labelColor=050606)
![three.js](https://img.shields.io/badge/three.js-r128-ff8a5c?style=flat-square&labelColor=050606)
![Build step](https://img.shields.io/badge/build%20step-none-a8e06c?style=flat-square&labelColor=050606)

</div>

## Take the tour

| | |
|:--:|:--:|
| ![Portrait made of dots behind the word PORTFOLIO](screenshots/hero.jpg)<br>**A portrait in dots.** It turns with your cursor. Click it for a shockwave. | ![Portrait on a pixel grid beside a short introduction](screenshots/intro.jpg)<br>**A grid that bends.** Big pixels sharpen into a photo as you scroll. |
| ![Terminal showing a text portrait, with an eye and wireframe hands](screenshots/terminal.jpg)<br>**A terminal that answers.** Try `face`, `stack` or `theme glacier`. | ![Curved project screen for ThreatLens](screenshots/work.jpg)<br>**Curved project screens.** Eleven projects, each with its own room. |
| ![3D flight through a server corridor](screenshots/flight.jpg)<br>**A 3D flight** from C to Kotlin, Python and TypeScript. | ![Red night lane with contact links](screenshots/contact.jpg)<br>**A Kolkata night lane** where you can say hello. |

<details>
<summary><b>See it on a phone</b></summary>
<br>

![Four phone screens of the portfolio](screenshots/mobile.jpg)

</details>

## Live right now

| | |
|:--|:--|
| [![A glowing sphere of threat indicators](assets/images/work/lens-1.webp)](https://tlbyshara.netlify.app/) | **ThreatLens**<br>Give it one suspicious link. It finds the connections, scores the risk and keeps the evidence.<br><br>Python, FastAPI, React, Three.js, PostgreSQL<br><br>**[Live demo](https://tlbyshara.netlify.app/)** · [Film](https://tlbyshara.netlify.app/threatlens-demo.mp4) · [Code](https://github.com/sharamukh27-art/ThreatLens) |
| [![The word DONO split by a tall door](assets/images/work/dono-1.webp)](https://sharknocks.netlify.app) | **DONO**<br>A 3D door that only opens for two. Two people on two devices have to move together.<br><br>Next.js, TypeScript, Three.js, Supabase<br><br>**[Live site](https://sharknocks.netlify.app)** · [Code](https://github.com/sharamukh27-art/DONO) |
| [![PROJECT OS landing page with a violet sphere](assets/images/work/pos-1.webp)](https://sharos-snowy.vercel.app) | **PROJECT OS**<br>Boards, timelines, dependencies and workload for engineering teams.<br><br>Next.js, TypeScript, PostgreSQL, Prisma, Socket.IO<br><br>**[Live app](https://sharos-snowy.vercel.app)** · [Code](https://github.com/sharamukh27-art/PROJECTOS) |

## Projects you can play with on the site

### DONO

![Two lights side by side in front of an open door](screenshots/demo-dono.jpg)

Move both lights together and the door gives way.

### AI Cyber Digital Twin

![Attack path crossing a company network, with each step marked as seen or missed](screenshots/demo-digital-twin.jpg)

A safe copy of a company network. Attack it, see which defence failed, and prove the fix before touching the real thing.

- Six attack scenarios mapped to MITRE ATT&CK techniques, on a 25-device sample company
- The same network, scenario and seed always give the same result
- Every suggested fix is tested on a sandbox copy and checked for regressions
- AI explanations are checked against the findings and can only cite sources they were given

The demo on the site replays recorded output from this simulator. **Built with** Python, FastAPI, MongoDB, NetworkX and ChromaDB. **[Read the code](Desktop/DIGITAL%20TWIN/backend)**

<details>
<summary><b>Run its test suite</b> (601 tests)</summary>

```bash
cd "Desktop/DIGITAL TWIN/backend"
pip install -r requirements-dev.txt
python -m pytest
```

</details>

### ResQMesh

![Thirty phones linked by short range radio, with an SOS spreading between them](screenshots/demo-resqmesh.jpg)

An Android app, in active development, that carries SOS messages from phone to phone over Bluetooth LE and Wi-Fi Direct when there is no signal. **Built with** Kotlin, Jetpack Compose, Hilt and Room. **[Read the code](https://github.com/sharamukh27-art/ResQMesh)**

### IoT Afterlife Protocol

![Checklist of warning signs with the verdict orphan candidate](screenshots/demo-iot-afterlife.jpg)

What happens to a smart device when its maker walks away? This software prototype finds abandoned devices from evidence, then lets a community review, sign and release patches. **Built with** Python, FastAPI, MongoDB, MQTT, Solidity and React. **[Read the code](https://github.com/sharamukh27-art/IAP)**

### Student Result System

![Report card with sliders for five subjects](screenshots/demo-report-card.jpg)

A C99 program that stores, ranks and reports student results, with input validation, automatic saving and dated backups. **[Read the code](https://github.com/sharamukh27-art/student-result-management-system)**

## More projects

![Project screens for Model UN, EduConnect, SHAR-X and Emotion Detection](screenshots/more-projects.jpg)

| Project | What it does | Built with |
|---|---|---|
| [Model UN Conference](https://github.com/sharamukh27-art/mun-conference1) | Registration for delegates and a private dashboard for organisers | Next.js, MongoDB, Framer Motion |
| [EduConnect AI](https://github.com/sharamukh27-art/educonnect-ai) | Saves each admission enquiry, sorts it with AI and alerts staff | Next.js, Supabase, n8n |
| [SHAR-X AI](https://github.com/sharamukh27-art/SHARX-AI) | A personal assistant with its own memory, on local or cloud models | FastAPI, ChromaDB, React |
| [Face Emotion Detection](https://github.com/sharamukh27-art/FACE-DETECTION-PROJECT) | Reads seven emotions from a live webcam | TensorFlow, Keras, OpenCV |

## How the site works

| Part | What happens |
|---|---|
| Dotted portrait | One 440px image stores light, depth and natural grey in its red, green and blue channels. A WebGL shader turns it into dots and moves them all on the GPU. |
| Pixel grid | Canvas 2D redraws each cell with its corners pushed away from the pointer. |
| Attack demo | Recorded simulator runs, before and after changing one security control. |
| Mesh demo | Follows the app's rules: forward each message once, and spend one hop each time. |
| 3D flight | three.js instanced meshes, driven by scroll position. |

Animation is switched off for visitors who ask their device for reduced motion.

## Run it locally

```bash
git clone https://github.com/sharamukh27-art/SharanyaVerse.git
cd SharanyaVerse
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

```
index.html            page and styles
assets/js/app.js      animation, terminal and demos
assets/js/data.js     simulator runs and the portrait map
assets/images/work/   project screenshots
screenshots/          images in this README
Desktop/DIGITAL TWIN  the digital twin backend
archive/              version 1 of this site and its notes
```

<div align="center">
<br>

**Building something interesting? [Say hello](mailto:sharamukh27@gmail.com).**

</div>
