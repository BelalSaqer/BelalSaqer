# Hello, I'm Belal

**I build, test and ship real-time mobile and web apps with Flutter, in Arabic and English.**

[Portfolio](https://belalsaqer.web.app) · [LinkedIn](https://linkedin.com/in/belalsaqer) · [belal7saqer@outlook.com](mailto:belal7saqer@outlook.com)

- **Internship, Nov 2026,** at a POS solutions company: connected its production Flutter kiosk to a web designer without rewriting the app, turned that designer into seven guided steps (Angular), and wrote 462 tests
- **Freelance, 2022 to 2025:** 75+ client projects, from complete apps to new features and fixes
- **Own projects:** three live projects below, backed by 2,400+ automated tests and CI
- **Research:** co-author of a [preprint](https://doi.org/10.5281/zenodo.22540659) on Edge AI and Digital Twin systems
- **Education:** Computer Science, Misr University for Science and Technology, 2026. Silver Medal, Huawei ICT Competition

Based in Saudi Arabia, open to on-site and remote roles worldwide.

## Featured Projects

### Digital Twin for Industrial Machines

[![Digital Twin: three phone screens with a factory dashboard, machines and a CNC machine's readings](covers/digital-twin.png)](https://digital-twin-showcase.web.app/)

Factory machines monitored live, with failure predictions on the phone. Graduation project by a team of 5, graded A*. **My part: the Flutter mobile app.**

- State layer and live MQTT telemetry: a dashboard, sensor readings and failure predictions in real time
- The team's model output (LSTM remaining-life predictions, SHAP explanations) turned into maintenance alerts
- Role-based access (Admin/Engineer/Viewer), enforced since graduation by Firestore Security Rules

[Repository](https://github.com/BelalSaqer/DigitalTwin_For_Industrial_Machines) · [Showcase](https://digital-twin-showcase.web.app/) · [Preprint](https://doi.org/10.5281/zenodo.22540659)

### Kiosk Blueprint

[![Kiosk Blueprint: the web designer with its live preview, and the ordering app on a phone](covers/kiosk-blueprint.png)](https://kiosk-blueprint-demo.web.app)

Design a self-order kiosk, then run it on a kiosk, a tablet or a guest's phone. It began in my internship, is published brand-free with the company's permission, and I have extended it since. The small design server is the company's.

- A guided seven-step designer (Angular) with a live preview you can order on
- A Flutter app with QR table ordering, from 280 to 3840 px, by touch, mouse or keyboard
- A full audit, with a data-loss bug and two security issues in imported design files fixed
- 1,360+ automated tests, with CI on every push

[Repository](https://github.com/BelalSaqer/kiosk-blueprint) · [Designer demo](https://kiosk-blueprint-demo.web.app) · [Kiosk demo](https://kiosk-blueprint-kiosk.web.app)

### FlowBoard

[![FlowBoard: a task board on a computer and the list of boards on a phone](covers/flowboard.png)](https://flowboard-app.web.app)

A task board that moves on every open device as it happens. Built solo.

- Live drag and drop, presence, undo and conflict detection on Firestore listeners and Riverpod
- Owner/Editor/Viewer roles enforced by Firestore Security Rules, with a dedicated test suite that simulates attacks
- AI-suggested subtasks through a Cloudflare Worker that verifies the user and limits usage, so the AI service is never exposed to the browser
- 600+ automated tests, with CI on every pull request

[Repository](https://github.com/BelalSaqer/FlowBoard) · [Live demo](https://flowboard-app.web.app): choose "Continue as guest"

### Solar System Visualization

[![Solar System: close to Uranus on a computer, and the whole system on a phone](covers/solar-system.png)](https://solar-system-3d-viz.web.app)

An interactive solar system, drawn from scratch without a 3D engine. Built solo.

- A timeline, a quiz, NASA's picture of the day with Arabic translation, and an AI astronomy assistant
- Frame time cut from about 8 ms to 5 ms (measured in Chrome), textures from 10.2 MB to 1.3 MB
- The assistant runs on Cloudflare Workers: no API keys in the app, and a cost-based limit per visitor and per day
- 520+ automated tests

[Repository](https://github.com/BelalSaqer/Solar-System-Visualization) · [Live demo](https://solar-system-3d-viz.web.app)

## Tech Stack

- **Languages:** Dart, TypeScript, Python, C++, Java, C#
- **Mobile:** Flutter, Riverpod, Bloc/Cubit, Provider, Firebase, REST APIs, SQLite, Hive, Arabic/RTL localization
- **Web:** Angular, Vitest, Angular TestBed, IndexedDB; familiar with ASP.NET Core APIs
- **Backend and AI:** FastAPI, Cloudflare Workers, MQTT, TensorFlow Lite, SHAP, LLM API integration
- **Tools:** Git and GitHub, GitHub Actions, Figma, Firebase Hosting, Playwright
