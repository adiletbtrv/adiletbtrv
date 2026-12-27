<p align="center">
  <img src="assets/adilet-batyrov-banner-rounded.svg" width="100%" alt="Adilet Batyrov · Full-Stack, Mobile, Embedded">
</p>

### profile

I build software that keeps working when the network drops, from a smart cane to a warehouse terminal. Final-year software engineering student at Ala-Too International University.

📍 Bishkek, Kyrgyzstan<br>
🌐 [LinkedIn](https://www.linkedin.com/in/adilet-batyrov/) · ✉️ [adiletbatyrov2009@gmail.com](mailto:adiletbatyrov2009@gmail.com)

### stack

<img src="https://skillicons.dev/icons?i=ts,py,kotlin,cpp,cs,rust,java,react,dotnet,fastapi,postgres,tauri,arduino,githubactions&amp;perline=14&amp;theme=dark" width="620" alt="TypeScript, Python, Kotlin, C++, C#, Rust, Java, React, .NET, FastAPI, PostgreSQL, Tauri, Arduino and GitHub Actions">

**Web & APIs** · React, Fastify, FastAPI, ASP.NET Core, PostgreSQL<br>
**Mobile, desktop & hardware** · Expo, Jetpack Compose, Tauri, Arduino<br>
**Offline & ML** · Dexie.js, IndexedDB, WebSockets, LiteRT, ONNX

### projects

**[Argus](https://github.com/adiletbtrv/argus)** · Team & Software Lead<br>
Wrote the Arduino firmware and offline Android app for a smart cane.<br>
**~$69 in hardware** excluding the phone · **Top 15 of 159** at Physical AI Hackathon

**[EchoSign](https://github.com/adiletbtrv/echosign)** · Tech Lead<br>
Built the operator console, WebSocket API and sign recognition pipeline. Integrated the team's Android client.<br>
**21/23 correct** on held-out examples across four isolated signs

**[Sapremo WMS](https://github.com/adiletbtrv/sapremo-warehouse)** · Software Engineering Intern at MITS<br>
Coordinated six interns, led the Tauri migration and built offline sync.<br>
**~50% lower client RAM use** during the internship · [Demo with mock data](https://sapremo-warehouse.vercel.app)

**[OkuuLib](https://github.com/adiletbtrv/Okuulib_Frontend)** · Tech Lead & Lead Frontend<br>
Led a seven-student team, assigned tasks, approved design, fixed backend issues and built the mobile reader.<br>
**TEENNOVATION 2025** · Individual finalist · Team Impact Award

<p align="center">
  <a href="https://argus-smart-cane.vercel.app"><img src="assets/argus-demo-rounded.svg" width="48%" alt="Explore the Argus 3D simulator"></a>
  <a href="https://echosign-gesture-check.vercel.app/"><img src="assets/echosign-demo-rounded.svg" width="48%" alt="Try EchoSign on recorded signs"></a>
</p>
<p align="center">
  <a href="https://argus-smart-cane.vercel.app">Explore Argus in 3D</a> · <a href="https://echosign-gesture-check.vercel.app/">Try EchoSign on recorded signs</a>
</p>

### packet drop

<img src="assets/packet-drop.svg" width="640" alt="Warehouse terminal offline. One stock edit is unsent.">

Wi-Fi drops as you log a stock edit. What's your move?

<details>
<summary>Retry the request</summary>

**Still offline.** A retry alone won't save the edit if the terminal closes.

</details>

<details>
<summary>Save the edit on the terminal</summary>

**Stock edit saved.** Sapremo queues the change in IndexedDB and sends it when the connection returns.

</details>

<details>
<summary>Wait for Wi-Fi</summary>

**The aisle is getting crowded.** The operator can't move on until the edit is saved.

</details>
