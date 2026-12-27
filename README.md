<p align="center">
  <img src="assets/adilet-batyrov-banner-rounded.svg" width="100%" alt="Adilet Batyrov · Full-Stack, Mobile, Embedded">
</p>

### profile

I'm in my final year at the IT & Business College of Ala-Too International University. I like projects I can test away from my desk. A cane that can warn you when its phone disconnects. A warehouse terminal that can take a stock edit while Wi-Fi is down. A mobile reader that handles images as well as text.

📍 Bishkek, Kyrgyzstan<br>
🌐 [LinkedIn](https://www.linkedin.com/in/adilet-batyrov/) · ✉️ [adiletbatyrov2009@gmail.com](mailto:adiletbatyrov2009@gmail.com)

### core stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,cpp,kotlin,cs,react,dotnet,fastapi,postgres,arduino,tauri,git,githubactions&amp;perline=14&amp;theme=dark" alt="TypeScript, JavaScript, Python, C++, Kotlin, C#, React, .NET, FastAPI, PostgreSQL, Arduino, Tauri, Git, and GitHub Actions" width="620">
</p>

**Languages** · `TypeScript` `JavaScript` `Python` `SQL` `C++17` `Kotlin` `C#`<br>
**Web & backend** · `React` `Fastify` `FastAPI` `ASP.NET Core` `EF Core` `PostgreSQL`<br>
**Mobile, desktop & hardware** · `React Native` `Expo` `Jetpack Compose` `Tauri` `Arduino`<br>
**Offline, ML & tooling** · `Dexie.js` `IndexedDB` `WebSockets` `LiteRT` `ONNX Runtime` `Git` `GitHub Actions`

---

### projects

#### [Argus](https://github.com/adiletbtrv/argus)

**Assistive smart cane** · Team & Software Lead

The cane can warn you about a nearby obstacle even if the phone drops out. I led our five-student team and wrote the Arduino firmware and offline Android app. Running vision on the phone kept the clip-on parts near **$69**, excluding the phone.

`C++17` `Arduino` `Kotlin` `Jetpack Compose` `LiteRT`

<details>
<summary>Firmware, Android, and awards</summary>

The firmware reads an ultrasonic sensor, tracks tilt with hysteresis, and sends one-way Bluetooth telemetry. The Android app recognizes 23 obstacle classes offline and plays close-obstacle alerts ahead of navigation audio. My teammates handled soldering, assembly, and the 3D-printed enclosure. We tested the prototype indoors.

In December 2026, Argus took **1st at Innovation Week**, **3rd at the Inclusive Hackathon**, and reached the **top 15 out of 159 applications** at the Physical AI Hackathon.

</details>

#### [EchoSign](https://github.com/adiletbtrv/echosign)

**Sign recognition at service counters** · Team Lead

A visitor scans a QR code, makes a sign in the Android app, and can read the operator's reply in Russian or Kyrgyz. I led the four-student capstone, built the web console, API, and model service, and integrated my teammate's Android client.

`TypeScript` `Fastify` `PostgreSQL` `FastAPI` `ONNX`

<details>
<summary>Model, evaluation, and deployment</summary>

I trained an RBF-SVM on four isolated Slovo signs and exported it to ONNX. Five-fold cross-validation across disjoint groups of signers gave **66.7% recall (52/78)** and a **0.14% false-positive rate (27/19,060)** on out-of-vocabulary windows. The team contributed the Android foundation, gesture dictionary, and QA cases. I handled staging, CI, and fixes for capture timing and WebSocket recovery.

</details>

#### [Sapremo WMS](https://github.com/adiletbtrv/sapremo-warehouse)

**Offline-first warehouse client** · Software Engineering Intern at MITS

Low-memory terminals and spotty Wi-Fi shaped this project. I coordinated six interns, led the move from Electron to Tauri, and built the sync queue for warehouse edits. The OS WebView cut client RAM use by **about 50%** during the internship.

`TypeScript` `React` `Tauri` `Dexie.js` `IndexedDB` `WebSockets`

<details>
<summary>Sync and demo</summary>

Edits go into an IndexedDB queue. The client retries them after reconnecting, using idempotency keys so retries can be recognized. It reconciles pending edits with incoming STOMP updates. The [browser deployment](https://sapremo-warehouse.vercel.app) opens to a login screen and uses mock warehouse data.

</details>

#### [OkuuLib](https://github.com/adiletbtrv/Okuulib_Frontend)

**Digital library and AI reader** · Mobile Developer

I led the technical work for our seven-student team. I assigned tasks, followed everyone's progress, approved the design, and fixed backend issues. On mobile, I built the reader for HTML and image chapters and the Aitu chat over WebSocket.

`React Native` `Expo` `TypeScript` `TanStack Query` `Zustand`

<details>
<summary>Mobile client and TEENNOVATION</summary>

I added query caching, secure token storage on mobile, and a queue that holds requests while the client refreshes an expired token. At TEENNOVATION 2025, I received a personal **Finalist** certificate and Team OkuuLib received the **Impact Award**.

</details>

---

### try the demos

<p align="center">
  <a href="https://argus-smart-cane.vercel.app"><img src="assets/argus-demo-rounded.svg" width="48%" alt="Argus landing page and cane preview"></a>
  <a href="https://echosign-gesture-check.vercel.app/"><img src="assets/echosign-demo-rounded.svg" width="48%" alt="EchoSign gesture checker with example signs and expected replies"></a>
</p>

<p align="center">
  <a href="https://argus-smart-cane.vercel.app">Explore Argus in 3D</a> · <a href="https://echosign-gesture-check.vercel.app/">Try EchoSign on recorded signs</a>
</p>
