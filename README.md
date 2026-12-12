<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="final_logo/vakyam_clean_horizontal_lockup.png" />
  <source media="(prefers-color-scheme: light)" srcset="final_logo/vakyam_clean_light_master.png" />
  <img src="final_logo/vakyam_clean_horizontal_lockup.png" alt="Vakyam (वाक्यम्) logo" width="460"/>
</picture>

# Vakyam (v2.0)

<sub>वाक्यम् · <i>sentence</i> · <b>Gaze → Keywords → Sentence → Voice &amp; 2-Way Call</b></sub>

<br/><br/>

An indigenous Android Augmentative and Alternative Communication (AAC) system for people with **severe speech and motor impairment**. Using only a smartphone front camera, **Vakyam 2.0** reads six eye gestures, turns single-gesture keywords into natural **English or Hinglish** sentences completely offline, speaks them aloud in the room, and places live **two-way multilingual caregiver phone calls across 11 Indian languages** — with zero infrared trackers or dedicated assistive hardware.

<br/>

[![Website](https://img.shields.io/badge/Website-vakyam.duckdns.org-0f172a?style=for-the-badge)](https://vakyam.duckdns.org)
[![Pitch Deck](https://img.shields.io/badge/Pitch_Deck-Canva-1d4ed8?style=for-the-badge)](https://canva.link/vlz7nlttdbuhxkp)
[![Releases](https://img.shields.io/badge/Download_APK-GitHub_Releases-1e3a8a?style=for-the-badge)](https://github.com/harshadd-ops/vakyam/releases)
[![Unit Tests](https://img.shields.io/badge/Unit_Tests-404%2F404_Passing-15803d?style=for-the-badge)](#testing)
[![Call Languages](https://img.shields.io/badge/Call_Languages-11_Indian_Languages-0f766e?style=for-the-badge)](#building-with-bolna)

<br/>

[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B_(API_26)-3ddc84?logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7f52ff?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Java 17](https://img.shields.io/badge/Java-17-e76f00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.7.0-5c3ee8?logo=opencv&logoColor=white)](https://opencv.org/)
[![ML Kit](https://img.shields.io/badge/ML_Kit-Face_Detection_16.1.5-4285f4?logo=google&logoColor=white)](https://developers.google.com/ml-kit/vision/face-detection)
[![LiteRT-LM](https://img.shields.io/badge/LiteRT--LM-0.17.1-ff6f00)](https://ai.google.dev/edge/litert)
[![Gemma 4 E2B](https://img.shields.io/badge/Gemma-4_E2B-1a73e8)](https://ai.google.dev/gemma)
[![sherpa-onnx](https://img.shields.io/badge/sherpa--onnx-Whisper_1.13.8-0f766e)](https://github.com/k2-fsa/sherpa-onnx)
[![Bolna AI](https://img.shields.io/badge/Bolna_v2-Sarvam_AI_Telephony-1e3a8a)](https://www.bolna.ai/)

<br/>

**[Official Website](https://vakyam.duckdns.org)** ·
**[Pitch Deck](https://canva.link/vlz7nlttdbuhxkp)** ·
**[Download APK Releases](https://github.com/harshadd-ops/vakyam/releases)** ·
**[Vakyam Version 2 Demo (3:35)](https://youtu.be/MEsHwvEqzs4)** ·
**[Vakyam Version 1 Demo (4:51)](https://youtu.be/XGh9Gx7P4Ms)** ·
**[ICU Bedside Short (0:32)](https://youtube.com/shorts/Bg2RnMts7lc)**

</div>

---

> **The user must never speak a bare word.** Whatever the local model returns — nothing, an echo of the keywords, the wrong script, or a timeout — Vakyam still produces a complete, first-person sentence completely offline. And when the caregiver is in another room or at work, a single glance places a live two-way phone call across 11 Indian languages.

> **Verification note.** Every threshold, dwell window, test count (`404/404` unit tests passing in `5.226s` across `46` test files), and class reference below is verified directly against `com.vakyam.bolna` (`v2.0`). UI captures (`docs/assets/screenshots/v2/` and `docs/assets/screenshots/`), live site assets (`https://vakyam.duckdns.org`), and clinical/award photos (`docs/assets/events/`) correspond to working builds and real trials.

---

## Table of contents

- [Demo videos](#demo-videos) · [Overview](#overview) · [Why this is different](#why-this-is-different) · [Achievements at big stage](#achievements-at-big-stage)
- [Co-innovators & team](#co-innovators--team) · [Vakyam 2.0 product walkthrough](#vakyam-20-product-walkthrough) · [End-to-end conversation & call flow](#end-to-end-conversation--call-flow)
- [System architecture](#system-architecture) · [Repository structure](#repository-structure) · [The gaze pipeline](#the-gaze-pipeline)
- [Algorithms](#algorithms) · [On-device sentence generation](#on-device-sentence-generation) · [English and Hinglish](#english-and-hinglish)
- [Sensor safeguards](#sensor-safeguards) · [Building with Bolna](#building-with-bolna) · [Deployments, releases & packages](#deployments-releases--packages)
- [Visual gallery](#visual-gallery) · [Technology stack](#technology-stack) · [Installation](#installation) · [Running](#running)
- [Feature matrix](#feature-matrix) · [Testing](#testing) · [Architecture docs](#architecture-docs) · [License](#license)

---

## Demo videos

Click either preview below to watch on YouTube (`Version 2` with live 2-way calling and `Version 1` 100% offline walkthrough):

<table width="100%">
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="https://youtu.be/MEsHwvEqzs4">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="docs/assets/thumbnails/vakyam-v2-dark.png" />
          <source media="(prefers-color-scheme: light)" srcset="docs/assets/thumbnails/vakyam-v2-light.png" />
          <img src="docs/assets/thumbnails/vakyam-v2-dark.png" alt="Vakyam Version 2 Demo — On-Device Eye-Gaze Speech & Live 2-Way Calling (3:35)" width="100%"/>
        </picture>
      </a>
      <br/>
      <b><a href="https://youtu.be/MEsHwvEqzs4">▶ Watch Vakyam Version 2 Demo (3:35)</a></b><br/>
      <sub>Offline 4-group Gemma 4 speech, live 2-way Bolna calling, dark-room ring light, uncut ALS bedside trial &amp; national stage wins.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="https://youtu.be/XGh9Gx7P4Ms">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="docs/assets/thumbnails/vakyam-v1-dark.png" />
          <source media="(prefers-color-scheme: light)" srcset="docs/assets/thumbnails/vakyam-v1-light.png" />
          <img src="docs/assets/thumbnails/vakyam-v1-dark.png" alt="Vakyam Version 1 Demo — 100% Offline Eye-Gaze Communication & Bedside Trial (4:51)" width="100%"/>
        </picture>
      </a>
      <br/>
      <b><a href="https://youtu.be/XGh9Gx7P4Ms">▶ Watch Vakyam Version 1 Demo (4:51)</a></b><br/>
      <sub>100% offline eye calibration, Quick Chat, 4-group gaze typing, deliberate-blink QWERTY Spell mode, sensor guards &amp; bedside trial.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <b>Clinical ICU Validation Short (0:32):</b> <a href="https://youtube.com/shorts/Bg2RnMts7lc">Watch Noble Hospital Pune Bedside Trial on YouTube Shorts</a><br/>
  <b>Pitch Deck:</b> <a href="https://canva.link/vlz7nlttdbuhxkp">View on Canva</a> · <a href="VAKYAM%20PITCH%20DECK.pdf">Download PDF</a> · <a href="VAKYAM%20PITCH%20DECK.pptx">Download PPTX</a>
</p>

---

## Overview

People with ALS, motor neuron disease, brainstem stroke, cerebral palsy, or ICU tracheostomy often experience severe speech and motor impairment while retaining eye control. Dedicated infrared eye-tracking rigs (such as Tobii Dynavox) cost ₹3.5–12+ lakh, wash out in bright sunlight, and rely on English-first UIs.

**Vakyam** (वाक्यम्, Sanskrit for *sentence*) turns an everyday **Android 8.0+** smartphone into a complete clinical communication system:

1. **Six-gesture bedside communication:** The front camera tracks **left, right, up, up-left, up-right, and deliberate eye closure** (plus a **Blink-Only QWERTY** fallback for users who cannot hold directional gaze).
2. **Keywords → Full Sentence (100% Offline):** Instead of slow letter-by-letter typing, the user selects keywords on a four-group ambiguous keyboard (`1 gesture per letter`), and an on-device **Gemma 4 E2B** model (or instant deterministic `fallbackSentence()` on budget 4 GB phones) expands them into a complete English or Hinglish sentence — contextualized by what the caregiver just said via **on-device Whisper**.
3. **Voice Beyond the Room (`Bolna v2 + Sarvam AI`):** When the caregiver is in the kitchen or away at work, looking right on Finish — or choosing **Call** / **Talk** from Home — places a live **two-way PSTN phone call in 11 Indian languages**, displays real-time caregiver speech captions on screen, switches dynamically between **Yes/No** and full-keyboard replies mid-call, and supports eye-triggered **SOS transfer**.

---

## Why this is different

| Capability | Typical camera-based AAC | Imported IR eye-trackers | **Vakyam 2.0** |
| :--- | :--- | :--- | :--- |
| **Hardware** | Mounted tablet or head tracking | ₹3.5L–₹12L+ dedicated IR rig | **Any Android 8.0+ phone**, front camera only |
| **Sentence building** | Letter-by-letter or fixed 20-phrase grid | Small gaze keys | **1-gesture/letter ambiguous keyboard → full LLM sentence** |
| **Offline edge AI** | Cloud-only or none | Desktop OS | **100% offline in-room**: Gemma 4 E2B (`LiteRT-LM`) + Whisper (`sherpa-onnx`) + `<250 MB` Tier A fallback |
| **Indian languages** | Primarily English | Primarily English | **English & Hinglish** offline; **11 Indian languages** (`16` Sarvam `bulbul:v3` voices) on live calls |
| **Remote calling** | Impossible (in-room speaker only) | No 2-way PSTN voice agent | **Live Bolna v2 + Sarvam 2-way PSTN calls**, real-time captions, `Yes/No` mid-call intercept & **SOS `transfer_call`** |
| **Hand-held & dark ICU** | Breaks on pillow sag or dark room | IR fails in sunlight | **Zero-mean MSE**, `35 m/s³` IMU jerk breaker, `1€` filter, **3 lux dark-room ring light** & `RestController` |
| **Long-session safety** | None | Hardware fan | **Thermal tiers, 42 °C / 45 °C charging-heat alarm, 2700 K warm tint, blink-rate rest reminder** |
| **Verification** | Anecdotal | Proprietary | **404/404 JVM unit tests** (`46` files), built-in WPM/SPC typing test with CSV export & Noble ICU trials |

---

## Achievements at big stage

Proven under high-pressure national builder stages in Bengaluru and validated at real patient bedsides in Pune:

| Stage / Clinical Milestone | Recognition & Prize | Scale & Impact |
| :--- | :--- | :--- |
| **Y Combinator × Bolna Symphony 2026 ("Path to YC")** *(Bengaluru)* | **Top 5 Finalist & Gold Builder Award · ₹60,000** | Competed against **2,000+ open-bracket registrations** (funded companies & industry builders, no student track) at The LaLiT Ashok; earned direct **1-on-1 YC General Partner interview eligibility**. |
| **vivo × iQOO Hackathon 2026 — National Grand Finale** *(Bengaluru)* | **1st Runner-Up (Student Track) · ₹2,00,000** | Selected Top 3 out of **60,000+ registrations** nationwide (`₹40L+` prize pool); built Vakyam's real-time eye-gaze & offline Gemma 4 core across the 48-hour Grand Finale. |
| **Noble Hospital, Pune — ICU & ALS Bedside Validation** *(Pune)* | **Live Patient Validation** | Validated bedside at **Noble Hospital, Pune (ICU Beds 27 & 29)** with intubated patients and in a home supine trial with an individual with late-stage ALS. |

<table width="100%">
  <tr>
    <td align="center" width="33.3%" valign="top">
      <img src="docs/assets/events/yc-bolna-symphony-award.png" alt="Y Combinator x Bolna Symphony 2026 — Top 5 Finalist & ₹60,000 Gold Builder Award" width="100%"/><br/>
      <b>YC × Bolna Symphony 2026 (Bengaluru)</b><br/>
      <sub>Top 5 Finalist &amp; ₹60,000 Gold Builder (2,000+ open entries)</sub>
    </td>
    <td align="center" width="33.3%" valign="top">
      <img src="docs/assets/events/iqoo-grand-finale-2lakh.png" alt="vivo x iQOO Hackathon 2026 Grand Finale Bengaluru — ₹2,00,000 1st Runner-Up" width="100%"/><br/>
      <b>vivo × iQOO National Grand Finale (Bengaluru)</b><br/>
      <sub>₹2,00,000 1st Runner-Up (60,000+ registrations)</sub>
    </td>
    <td align="center" width="33.3%" valign="top">
      <img src="docs/assets/events/noble-hospital-icu-bed27.png" alt="Noble Hospital Pune ICU Bed 27 — Bedside Patient Validation" width="100%"/><br/>
      <b>Noble Hospital, Pune (ICU Bed 27)</b><br/>
      <sub>Bedside patient validation (<a href="https://youtube.com/shorts/Bg2RnMts7lc">0:32 Short</a>)</sub>
    </td>
  </tr>
</table>

---

## Co-innovators & team

> **Proven Builders at Big Stage** — Three 3rd-year engineering students from **Pune Institute of Computer Technology (PICT), Pune**, working across hardware-constrained vision, on-device AI, and clinical telephony. Beyond winning on national Bengaluru stages with Vakyam, the team has been vetted across top national and international engineering hackathons and live hospital bedsides.

<table width="100%">
  <tr>
    <td align="center" width="33.3%" valign="top">
      <img src="docs/assets/team/srujan-satav.webp" width="150" alt="Srujan Satav"/><br/><br/>
      <b>Srujan Satav</b><br/>
      <i>Product Lead · Computer Vision &amp; Validation</i><br/>
      <sub>B.Tech. E&amp;TC (3rd Year) · PICT Pune</sub><br/><br/>
      <p align="left"><b>Role in Vakyam:</b> Real-time OpenCV Zero-Mean MSE eye-gaze tracker, ML Kit 16-pt eye contours, <code>1€</code> &amp; IMU <code>35 m/s³</code> stabilizers, <code>&lt;3 lux</code> ring-light, clinical ICU trials &amp; product positioning.</p>
      <a href="https://www.linkedin.com/in/satavsrujan/">LinkedIn</a> · <a href="https://github.com/sruj08">GitHub</a> · <a href="mailto:satavsrujan@gmail.com">Email</a>
    </td>
    <td align="center" width="33.3%" valign="top">
      <img src="docs/assets/team/harshad-dhavane.webp" width="150" alt="Harshad Dhavane"/><br/><br/>
      <b>Harshad Dhavane</b><br/>
      <i>Systems &amp; Android Lead · On-Device AI &amp; Telephony</i><br/>
      <sub>B.Tech. E&amp;TC (3rd Year) · PICT Pune</sub><br/><br/>
      <p align="left"><b>Role in Vakyam:</b> Native Android &amp; CameraX pipeline, on-device Gemma 4 E2B (<code>LiteRT-LM</code>) + offline Whisper STT, <code>SensorHealthController</code>, Bolna v2 + Sarvam AI 11-language telephony, Cloud Run relay &amp; <a href="https://vakyam.duckdns.org">vakyam.duckdns.org</a>.</p>
      <a href="https://www.linkedin.com/in/harshad-dhavane-b60154310/">LinkedIn</a> · <a href="https://github.com/harshadd-ops">GitHub</a> · <a href="mailto:dhavaneharshad7@gmail.com">Email</a>
    </td>
    <td align="center" width="33.3%" valign="top">
      <img src="docs/assets/team/mridul-bansal.webp" width="150" alt="Mridul Bansal"/><br/><br/>
      <b>Mridul Bansal</b><br/>
      <i>Core Language &amp; Quality Lead · Keyboards &amp; Tests</i><br/>
      <sub>B.Tech. Computer Engg. (3rd Year) · PICT Pune</sub><br/><br/>
      <p align="left"><b>Role in Vakyam:</b> 4-group ambiguous keyboard (<code>5,009 EN</code> / <code>1,068 HI</code> words + bigrams), <code>HinglishDetector</code>, <code>Yes/No</code> gaze intercept, Blink-Only QWERTY fallback, and the <code>404</code>-test JVM suite.</p>
      <a href="https://www.linkedin.com/in/mridulbansal4/">LinkedIn</a> · <a href="https://github.com/mridulbansal4">GitHub</a> · <a href="mailto:mridulbansal4@gmail.com">Email</a>
    </td>
  </tr>
</table>

---

## Vakyam 2.0 product walkthrough

Vakyam 2.0 opens with a 4-Act procedural splash ([`VakyamStartupSplashView`](app/src/main/java/com/demo/opencv/VakyamStartupSplashView.java)) that morphs directly into the **three-way Warm-Cream Home Hub** ([`home_page_display`](app/src/main/java/com/demo/opencv/fragments/home_page_display.java)): **Look Up (`Call`)**, **Look Left (`Quick chat`)**, **Look Right (`Talk`)**. Every gaze target can also be tapped so a caregiver can always step in.

<table width="100%">
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/home-v2.png" alt="Vakyam 2.0 Home Hub: Call, Quick chat, Talk" width="100%"/><br/>
      <b>1. Three-way Home Hub</b> — <code>Call</code> (Up), <code>Quick chat</code> (Left), <code>Talk</code> (Right) + <code>Calibrate</code> / <code>Settings</code>
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/calibrate-v2.png" alt="Vakyam 2.0 Calibrate: 6 eye templates" width="100%"/><br/>
      <b>2. Hands-free Calibration</b> — Six eye crops captured via <a href="app/src/main/java/com/demo/opencv/vision/CalibrationStabilityGate.kt"><code>CalibrationStabilityGate</code></a> &amp; <a href="app/src/main/java/com/demo/opencv/vision/CalibrationTemplateCheck.kt"><code>CalibrationTemplateCheck</code></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/quick-chat-v2.png" alt="Vakyam 2.0 Quick Chat clinical phrases" width="100%"/><br/>
      <b>3. Quick Chat (2 Glances)</b> — Clinical, basic, emotion &amp; <code>My phrases</code> cards with optional caregiver call prompt
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/yes-no-call-v2.png" alt="Vakyam 2.0 Yes/No caregiver call intercept" width="100%"/><br/>
      <b>4. Instant Yes / No Intercept</b> — <a href="app/src/main/java/com/demo/opencv/yesno/YesNoQuestion.kt"><code>YesNoQuestion</code></a> skips typing on binary questions (English, Hinglish &amp; live calls)
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/type-hinglish-v2.png" alt="Vakyam 2.0 Type + Hinglish LLM" width="100%"/><br/>
      <b>5. Ambiguous Keyboard + Offline LLM</b> — <code>terrace</code> + <i>&ldquo;aapko kaha jana hai&rdquo;</i> → <i>&ldquo;Mujhe terrace par jana hai.&rdquo;</i>
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/finish-sos-v2.png" alt="Vakyam 2.0 Finish & SOS overlay" width="100%"/><br/>
      <b>6. Finish &amp; Eye-Triggered SOS</b> — Speak offline in-room (<code>Speak</code>), return (<code>Back</code>), or place urgent <code>SOS</code> call
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/live-call-v2.png" alt="Vakyam 2.0 Bolna 2-way live call" width="100%"/><br/>
      <b>7. Bolna 2-Way Live Call</b> — <a href="app/src/main/java/com/demo/opencv/calls/CallScreen.kt"><code>CallScreen</code></a> &amp; <a href="app/src/main/java/com/demo/opencv/calls/CaptionController.kt"><code>CaptionController</code></a> relay real-time Hindi/English turns
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/v2/home-eta-v2.png" alt="Vakyam 2.0 Home ETA banner after call" width="100%"/><br/>
      <b>8. Post-Call ETA Banner</b> — <code>report_eta_to_vakyam</code> pins caregiver ETA (<i>&ldquo;Aap 5 minute mein aa rahe hain.&rdquo;</i>) onto Home
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/screenshots/v2/ring-light-darkroom-v2.png" alt="Vakyam 2.0 dark-room ring light in action" width="84%"/><br/>
  <i>9. Dark-Room Ring Light (<code>LowLightPolicy</code>, &lt;3 lux) — lights the user&apos;s face evenly in a pitch-dark room while subtracting its own lux contribution.</i>
</p>

### Additional core screens (`v1.0` reference captures)

<table width="100%">
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/spell.png" alt="Blink-only QWERTY Spell screen" width="100%"/><br/>
      <b>Spell (Blink-Only QWERTY)</b> — Row-then-key scanning (<a href="app/src/main/java/com/demo/opencv/features/blinkkeyboard/ScanningEngine.kt"><code>ScanningEngine</code></a>, 350–1200 ms deliberate blink)
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/sensor-health.png" alt="Sensor Health & telemetry panel" width="100%"/><br/>
      <b>Sensor Health</b> — Live thermal tier, battery °C, lux, CCT warm tint, and blink-rate safeguards
    </td>
  </tr>
</table>

---

## End-to-end conversation & call flow

```mermaid
flowchart LR
    A["Caregiver speaks or calls<br/>aapko khane me kya chahiye"] --> B["Audio input<br/>Whisper STT or Bolna Live Relay"]
    B --> C{"Binary yes or no<br/>question?"}
    C -- "yes" --> D["YES or NO overlay<br/>look left or right"]
    C -- "no" --> E["Talk keyboard<br/>4 letter groups, 1 gesture per letter"]
    E --> F["Pick keywords<br/>e.g. roti, dal"]
    F --> G["Sentence builder<br/>Gemma 4 E2B or deterministic fallback"]
    G --> H["Finish screen<br/>Speak, SOS, or Call"]
    D --> I["In-room Android TTS<br/>or Bolna 2-way PSTN call"]
    H --> I
    I --> J["PersonalLexicon + ETA banner<br/>learned for next time"]
    style G fill:#1e3a8a,stroke:#ffffff,color:#ffffff
    style I fill:#1e3a8a,stroke:#ffffff,color:#ffffff
```

---

## System architecture

Model-View-Presenter across four asynchronous layers: CameraX frame analysis, `SensorHealthController`, on-device Edge AI (`GemmaManager` + `OfflineSpeechRecognizer`), and remote telephony (`BolnaManager` + `BolnaLiveBridge` + `PatientCalls`).

```mermaid
flowchart TB
    subgraph VIEW["View Layer - MainActivity and Fragments"]
        CAM["CameraX Front Camera<br/>YUV to RGB Mat"]
        UI["Home 3-Way Hub · Quick Chat<br/>Talk · Spell · Calibrate · Data · Settings"]
        CALLUI["CallScreen · CaptionController<br/>YesNoOverlay · RestOverlay · RingLight"]
    end

    subgraph PRES["Presenter Layer"]
        P["Presenter<br/>routes gaze and blink events"]
    end

    subgraph VISION["vision/ - Gaze and Motion Pipeline"]
        MODEL["Model + GoogleFaceDetector<br/>ML Kit 16-pt eye contours"]
        EYE["EyeDetection<br/>zero-mean MSE + 1 Euro filter"]
        STAB["MotionSensorStabilizer<br/>IMU jerk guard + DwellSelector"]
    end

    subgraph TEXT["textEntry/ - Language and Context"]
        TEM["TextEntryManager + BlurryInput<br/>English and Hinglish lexicons"]
        HING["HinglishDetector + PersonalLexicon"]
    end

    subgraph AI["AI/ + calls/ - Edge AI and Telephony"]
        GEMMA["GemmaManager + Whisper<br/>LiteRT-LM and sherpa-onnx"]
        BOLNA["BolnaManager + PatientCalls<br/>Outbound, Inbound, SOS transfer"]
        BRIDGE["BolnaLiveBridge<br/>live turn and ETA sync"]
        RELAY["tools/bolna_live_relay.py<br/>Cloud Run or ADB Tunnel"]
    end

    subgraph SENS["sensors/ + rest/"]
        SHC["SensorHealthController<br/>FrameRateGovernor and RestController"]
    end

    CAM --> SHC --> P
    P --> MODEL --> EYE --> STAB --> P
    P --> TEM --> HING
    TEM --> GEMMA
    GEMMA --> TEM
    TEM --> UI
    P --> BOLNA --> CALLUI
    BOLNA <--> BRIDGE <--> RELAY
    SHC --> GEMMA
    SHC --> CALLUI
```

---

## Repository structure

```text
vakyam/
├── .github/workflows/ci-release-deploy.yml   # CI unit tests, APK GitHub Release, ghcr.io package & deploy
├── app/                                      # Android application (applicationId: com.vakyam.bolna, v2.0)
│   ├── build.gradle                          #   minSdk 26 · targetSdk 34 · Java 17 + Kotlin 2.4
│   ├── libs/                                 #   vendored sherpa-onnx AAR (offline Whisper STT)
│   └── src/
│       ├── main/
│       │   ├── assets/                       # EnglishWords (5,009) · HinglishWords (1,068) · Bigrams
│       │   ├── java/com/demo/opencv/
│       │   │   ├── MainActivity.java                 # View: CameraX analyzer, tabs, overlays
│       │   │   ├── Presenter.java                    # MVP gesture router
│       │   │   ├── UserDataManager.java              # Settings, calibration templates & Bolna config
│       │   │   ├── VakyamStartupSplashView.java      # 4-Act procedural launch animation
│       │   │   ├── VakyamLogoLockupDrawable.java     # Vector brand lockup on Home
│       │   │   ├── AI/                               # GemmaManager · BolnaManager · BolnaLiveBridge
│       │   │   │                                     #   BolnaCatalog · BolnaPayloads · BolnaExecution
│       │   │   │                                     #   BolnaTransport · BolnaJson · FacialTone
│       │   │   │                                     #   SosRequester · HelpStatus · GeminiManager
│       │   │   ├── calls/                            # PatientCalls · CallScreen · CaptionController · DistressPhrases
│       │   │   ├── vision/                           # Model · EyeDetection · GoogleFaceDetector
│       │   │   │                                     #   GazeDwellSelector · BallisticGestureDetector
│       │   │   │                                     #   NormalizedIrisEstimator · OneEuroFilter
│       │   │   │                                     #   MotionSensorStabilizer · PhoneMotionTracker
│       │   │   │                                     #   CalibrationStabilityGate · CalibrationTemplateCheck
│       │   │   ├── textEntry/                        # TextEntryManager · BlurryInput · KeyboardManager
│       │   │   │                                     #   QuickChatManager · HinglishDetector · HinglishLexicon
│       │   │   ├── features/blinkkeyboard/           # ScanningEngine · BlinkDetector · EyeClosureEstimator
│       │   │   ├── yesno/                            # YesNoQuestion · YesNoController · YesNoOverlay
│       │   │   ├── rest/                             # RestController · RestOverlay
│       │   │   ├── sensors/                          # SensorHealthController · ThermalPolicy · LowLightPolicy
│       │   │   │                                     #   BatteryThermalMonitor · BatteryHeatGuard · WarmTintPolicy · BlinkRateMonitor
│       │   │   ├── metrics/                          # TypingTest · TypingTrial · TrialReport (CSV export)
│       │   │   ├── personal/                         # PersonalLexicon · PrefsLexiconStore
│       │   │   ├── other/                            # AudioManager (TTS) · OfflineSpeechRecognizer
│       │   │   └── fragments/                        # home_page_display · text_mode_display · quick_chat_display ...
│       │   └── res/                                  # layouts, values + values-hi, brand drawables
│       ├── test/                                     # 46 JVM unit test files (404/404 passing)
│       └── androidTest/                              # On-device Gemma inference test
├── opencv/                                   # Vendored OpenCV Android SDK 4.7.0
├── tools/
│   └── bolna_live_relay.py                   # Zero-dependency live-call HTTP relay (echo filter + yes/no turn sync)
├── Dockerfile                                # Cloud Run / ghcr.io container for tools/bolna_live_relay.py
├── VAKYAM PITCH DECK.pdf                     # Official Vakyam Pitch Deck (PDF)
├── VAKYAM PITCH DECK.pptx                    # Official Vakyam Pitch Deck (PowerPoint)
├── final_logo/                               # Official Vakyam brand lockups & vector assets
└── docs/
    ├── architecture/
    │   ├── telephony.md                      # Bolna v2 + Sarvam AI 2-way telephony & live relay architecture
    │   └── sensors.md                        # Thermal, charging-heat, low-light ring & CCT eye-comfort architecture
    └── assets/
        ├── events/                           # YC × Bolna Bengaluru, iQOO Grand Finale Bengaluru & Noble ICU photos
        ├── screenshots/                      # Vakyam 2.0 (v2/) & Vakyam 1.0 reference captures
        ├── team/                             # Official Co-Innovator portraits
        └── thumbnails/                       # Minimalist Version 1 & Version 2 README video cards (light & dark)
```

---

## The gaze pipeline

One camera frame, start to finish ([`Model.classifyGaze`](app/src/main/java/com/demo/opencv/vision/Model.java)):

```mermaid
flowchart LR
    subgraph S1["1. Locate Eyes"]
        FR["RGB Frame"] --> ROT["Rotate 0, 90, 270, 180"]
        ROT --> MLK["ML Kit Face + Contours"]
        MLK --> CROP["Grayscale Eye Crops"]
    end
    subgraph S2["2. Classify Gaze"]
        TM["Zero-Mean MSE Match<br/>6 calibrated templates"]
        CL["Eyes Closed Check<br/>open prob at most 0.15"]
        ARB["Two-Eye Arbitration"]
        TM --> ARB
        CL --> ARB
    end
    subgraph S3["3. Reject Motion"]
        JERK{"IMU Jerk Over<br/>35.0 m/s3?"}
    end
    subgraph S4["4. Dwell Gate"]
        DW["Dwell Selector<br/>300 ms gaze, 450 ms closed"]
    end
    CROP --> TM
    MLK --> CL
    ARB --> JERK
    JERK -- "steady" --> DW
    JERK -- "shaking" --> X["Hold cancelled<br/>typing state preserved"]
    DW --> OUT["Confirmed Selection<br/>to Presenter"]
    style JERK fill:#1e3a8a,stroke:#ffffff,color:#ffffff
    style OUT fill:#1e3a8a,stroke:#ffffff,color:#ffffff
```

Before calibration, [`NormalizedIrisEstimator`](app/src/main/java/com/demo/opencv/vision/NormalizedIrisEstimator.kt), [`OneEuroFilter`](app/src/main/java/com/demo/opencv/vision/OneEuroFilter.kt), and [`BallisticGestureDetector`](app/src/main/java/com/demo/opencv/vision/BallisticGestureDetector.kt) keep navigation usable via left/right/up saccades.

---

## Algorithms

### Template matching on mean-removed eye crops
[`EyeDetection`](app/src/main/java/com/demo/opencv/vision/EyeDetection.java) compares each eye crop against that eye's six calibration templates using Mean Squared Error **after subtracting each image's mean brightness**, eliminating exposure drift and screen-glow bias. A match must stay below the sensitivity threshold *and* beat the runner-up (`best ≤ 0.9 × second-best`).

### Time-based dwell selection
[`GazeDwellSelector`](app/src/main/java/com/demo/opencv/vision/GazeDwellSelector.kt) runs on elapsed wall-clock time (`300 ms` + `≥ 3` frames for directional gaze; `450 ms` for intentional eye closure so `100–400 ms` natural blinks are ignored), because thermal throttling shifts camera rate between `10` and `30 fps`.

### IMU shock & tremor protection
[`MotionSensorStabilizer`](app/src/main/java/com/demo/opencv/vision/MotionSensorStabilizer.kt) computes linear-acceleration jerk (`J(t) = ||da/dt||`, default `jerkThreshold = 35.0f` m/s³, `suppressionDurationMs = 300L` ms) to pause gaze selection during wheelchair curb bumps without clearing typed words, while [`PhoneMotionTracker`](app/src/main/java/com/demo/opencv/vision/PhoneMotionTracker.kt) separates real shakes (`> 1.2 rad/s`) from mild hand tremor (`< 0.3 rad/s`).

### Four-group ambiguous keyboard & typing metrics
[`BlurryInput`](app/src/main/java/com/demo/opencv/textEntry/BlurryInput.java) assigns letters to 4 groups (`a-f`, `g-m`, `n-t`, `u-z` — `1 gesture per letter`) and ranks matches across `5,009` English words, `1,068` Hinglish words, bigrams, [`PersonalLexicon`](app/src/main/java/com/demo/opencv/personal/PersonalLexicon.kt), and caregiver speech context. [`metrics/`](app/src/main/java/com/demo/opencv/metrics) exports WPM, minimum-string-distance error rate, and selections per character (SPC) as CSV.

---

## On-device sentence generation

[`GemmaManager`](app/src/main/java/com/demo/opencv/AI/GemmaManager.kt) supports **Gemma 4 E2B** (`gemma-4-E2B-it.litertlm`, ~2.6 GB) via **Google LiteRT-LM** (`GPU → CPU` with a real probe inference) alongside a zero-overhead deterministic fallback:

- **Two-tier hardware design:** Budget `4 GB` smartphones (`₹7,000–₹10,000`) run the `<250 MB` Tier A core with deterministic `fallbackSentence()` (`water` → *"I would like some water, please."*, `paani` → *"Mujhe paani chahiye."*), while `8 GB+` devices run on-device **Gemma 4 E2B** sentence expansion (`1.36 s` logged CPU latency in testing).
- **Testing flag transparency:** [`GemmaManager.kt`](app/src/main/java/com/demo/opencv/AI/GemmaManager.kt#L514) ships with `LOCAL_LLM_ENABLED = false` by default for lightweight phone builds; set `true` after pushing `gemma-4-E2B-it.litertlm` to run full on-device 2B inference.
- **Guard rails:** Output is checked against blank strings, Devanagari leakage, bare keyword echoes, and `POWER_SAVER` thermal deferral.

---

## English and Hinglish

- **One Roman keyboard:** [`HinglishLexicon`](app/src/main/java/com/demo/opencv/textEntry/HinglishLexicon.kt) maps canonical Hinglish words and common spelling variants (`nahi` ← `nahin`, `nhi`, `nai`).
- **Automatic per-utterance detection:** [`HinglishDetector`](app/src/main/java/com/demo/opencv/textEntry/HinglishDetector.kt) classifies each phrase from Hinglish-only words, code-mixing, caregiver context, and prior turns — steering prediction ranking, Gemma examples, and Indian-English vs. Hindi TTS voice selection.

---

## Sensor safeguards

Architecture specification: [`docs/architecture/sensors.md`](docs/architecture/sensors.md).

| Safeguard | Reads | Action | Source |
| :--- | :--- | :--- | :--- |
| **Thermal governor** | `PowerManager` thermal status & headroom | `FULL` 30 fps → `BALANCED` 24 fps → `POWER_SAVER` 20 fps; defers LLM when hot | [`ThermalPolicy.kt`](app/src/main/java/com/demo/opencv/sensors/ThermalPolicy.kt) |
| **Charging-heat alarm** | Battery thermistor | Warm alert at `42 °C`; alarm-stream chime + spoken unplug prompt at `45 °C` while charging | [`BatteryHeatGuard.kt`](app/src/main/java/com/demo/opencv/sensors/BatteryHeatGuard.kt) |
| **Low-light ring light** | Front lux sensor | Draws bright edge ring below `3 lux` (`3 s` hold); subtracts own ring lux so it never self-cancels | [`LowLightPolicy.kt`](app/src/main/java/com/demo/opencv/sensors/LowLightPolicy.kt) |
| **Warm ambient tint** | CCT sensor | Smooth mired-space amber overlay up to `14%` alpha toward `2700 K` | [`WarmTintPolicy.kt`](app/src/main/java/com/demo/opencv/sensors/WarmTintPolicy.kt) |
| **Sleep / rest & blink** | Eye-open & blink rate | Dim rest overlay (`RestController`) after 1 min closed/absent; *"Rest your eyes"* under `6 blinks/min` | [`RestController.kt`](app/src/main/java/com/demo/opencv/rest/RestController.kt) |

---

## Building with Bolna

In-room speech stays completely offline. When a caregiver is out of earshot, Vakyam uses [Bolna v2](https://www.bolna.ai/) + **Sarvam AI** (`saaras:v4` STT + `bulbul:v3` TTS) for live two-way PSTN calling ([`docs/architecture/telephony.md`](docs/architecture/telephony.md)):

| Capability | How it works | Implementation |
| :--- | :--- | :--- |
| **Phone calls by eye** | Home **Call** / Finish **Call** (`POST /v2/call`), polled every `2 s` (`Queued → Ringing → On call → Done`) | [`BolnaManager.kt`](app/src/main/java/com/demo/opencv/AI/BolnaManager.kt), [`PatientCalls.kt`](app/src/main/java/com/demo/opencv/calls/PatientCalls.kt) |
| **Live-call relay & captions** | `tools/bolna_live_relay.py` (Cloud Run container via `Dockerfile` or `adb reverse` + tunnel) bridges `send_context_to_vakyam` & `wait_for_vakyam_reply`, filtering Bolna echo/fillers and rendering large gaze-paced captions | [`tools/bolna_live_relay.py`](tools/bolna_live_relay.py), [`BolnaLiveBridge.kt`](app/src/main/java/com/demo/opencv/AI/BolnaLiveBridge.kt), [`CaptionController.kt`](app/src/main/java/com/demo/opencv/calls/CaptionController.kt) |
| **Dynamic Yes/No & Talk switching** | Mid-call caregiver questions automatically open **YES / NO** (`yes_no`) or **Talk** (`open`) and speak the user's reply back on the live PSTN call | [`PatientCalls.kt`](app/src/main/java/com/demo/opencv/calls/PatientCalls.kt), [`YesNoController.kt`](app/src/main/java/com/demo/opencv/yesno/YesNoController.kt) |
| **Inbound Envoy & ETA** | Polls inbound agent executions (`15 s`) behind CG-NAT; `report_eta_to_vakyam` pins arrival ETA onto Home | [`BolnaManager.kt`](app/src/main/java/com/demo/opencv/AI/BolnaManager.kt), [`HelpStatus.kt`](app/src/main/java/com/demo/opencv/AI/HelpStatus.kt) |
| **SOS & human handoff** | Urgent distress phrases / Finish `SOS` trigger `transfer_call` to the emergency contact + optional alert webhook | [`SosRequester.kt`](app/src/main/java/com/demo/opencv/AI/SosRequester.kt), [`DistressPhrases.kt`](app/src/main/java/com/demo/opencv/calls/DistressPhrases.kt) |
| **11 Indian languages & 16 voices** | Hindi/Hinglish, English (India), Marathi, Tamil, Telugu, Bengali, Gujarati, Kannada, Malayalam, Punjabi, Odia across 16 `bulbul:v3` voices (plus facial mood tone via ML Kit) | [`BolnaCatalog.kt`](app/src/main/java/com/demo/opencv/AI/BolnaCatalog.kt), [`FacialTone.kt`](app/src/main/java/com/demo/opencv/AI/FacialTone.kt) |

### Setup (Bolna Live Relay & Demo Mode)

```bash
# Option A: Run local relay + USB phone bridge
python tools/bolna_live_relay.py --port 8765 --hold-seconds 9.0
adb reverse tcp:8765 tcp:8765
cloudflared tunnel --url http://localhost:8765

# Option B: Deploy zero-dependency relay via Docker / Cloud Run / GHCR
docker build -t vakyam-bolna-relay .
```

1. Add `BOLNA_API_KEY` (and optional `BOLNA_LIVE_BRIDGE_URL`) in `local.properties` or `.env` (both gitignored) or enter them in **Settings → Phone calls by eye**.
2. Tap **Provision / update agents** to create Outbound & Inbound Envoy agents from code, or toggle **Demo simulation** for offline scripted walkthroughs.

---

## Deployments, releases & packages

| Surface | Target | What ships |
| :--- | :--- | :--- |
| **Web Portal (Production Deployment)** | [**https://vakyam.duckdns.org**](https://vakyam.duckdns.org) | Live Vakyam showcase, multilingual clinical brief (English/Marathi) & `llms.txt`, linked under GitHub **Deployments** (`production`) |
| **Pitch Deck** | [**Canva**](https://canva.link/vlz7nlttdbuhxkp) · [**PDF**](VAKYAM%20PITCH%20DECK.pdf) · [**PPTX**](VAKYAM%20PITCH%20DECK.pptx) | Official Vakyam 2.0 pitch deck (interactive Canva link + root repository PDF & PowerPoint files) |
| **Android APK (Releases)** | [**GitHub Releases (`v2.0`)**](https://github.com/harshadd-ops/vakyam/releases) | Pre-built Android APK artifacts (`com.vakyam.bolna`, `minSdk 26`) with zero embedded API keys |
| **Live Relay Container (Packages / CI)** | [`.github/workflows/ci-release-deploy.yml`](.github/workflows/ci-release-deploy.yml) | Automated Gradle unit test gate (`404` tests), APK release builder & `ghcr.io` container pipeline for [`Dockerfile`](Dockerfile) |

---

## Visual gallery

All ten `v1.0` reference captures remain available under [`docs/assets/screenshots/`](docs/assets/screenshots/) alongside Vakyam 2.0 captures in [`docs/assets/screenshots/v2/`](docs/assets/screenshots/v2/):

<table width="100%">
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/calibrate.png" alt="Calibrate (v1.0)" width="100%"/><br/>
      <b>Calibrate (v1.0)</b> — six eye templates
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/type-letters.png" alt="Type, letter layer (v1.0)" width="100%"/><br/>
      <b>Type, letter layer (v1.0)</b> — 4 letter groups
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/type-words.png" alt="Type, word layer (v1.0)" width="100%"/><br/>
      <b>Type, word layer (v1.0)</b> — candidates for group sequence
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/type-sentence.png" alt="Keyword + question to sentence (v1.0)" width="100%"/><br/>
      <b>Keyword + question → sentence (v1.0)</b> — 1.36 s CPU
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/type-finish.png" alt="Finish (v1.0)" width="100%"/><br/>
      <b>Finish (v1.0)</b> — speak or go back
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/assets/screenshots/quick-chat.png" alt="Quick chat (v1.0)" width="100%"/><br/>
      <b>Quick chat (v1.0)</b> — categories
    </td>
  </tr>
</table>

---

## Technology stack

| Layer | Technology |
| :--- | :--- |
| **Platform** | Android `minSdk 26` · `targetSdk 34` (`com.vakyam.bolna` v2.0) · Java 17 + Kotlin 2.4 · AGP 8.13 |
| **Architecture** | Model-View-Presenter · Navigation component · ViewBinding · LiveData · Coroutines `1.10.2` |
| **Vision & Gaze** | CameraX `1.1` · Google ML Kit Face Detection `16.1.5` · OpenCV `4.7.0` (vendored) |
| **On-Device AI** | Gemma 4 E2B on LiteRT-LM `0.17.1` (GPU → CPU) + deterministic fallback |
| **Offline Speech** | Android `SpeechRecognizer` + Whisper (`base`, int8) via `sherpa-onnx` `1.13.8` + Android `TextToSpeech` |
| **2-Way Telephony** | Bolna v2 REST API + Sarvam AI (`saaras:v4` STT, `bulbul:v3` TTS) + Python `bolna_live_relay.py` (`Dockerfile`) |
| **Storage & Charts** | Jetpack DataStore · SharedPreferences · MPAndroidChart `3.1.0` |
| **Tests & CI** | JUnit 4 (`404` passing JVM tests across `46` files) + GitHub Actions CI/Release workflow |

---

## Installation

Install the pre-built APK directly from **[GitHub Releases](https://github.com/harshadd-ops/vakyam/releases)**, or build from source with **JDK 17** and an **Android 8.0+** phone:

```bash
git clone https://github.com/harshadd-ops/vakyam.git
cd vakyam
```

### 1. Build and install

```powershell
# Windows (PowerShell)
.\gradlew.bat :app:assembleDebug
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

```bash
# Linux / macOS
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 2. Push Gemma 4 E2B (~2.6 GB, optional for 8 GB+ devices)

```bash
adb push Models/gemma-4-E2B-it.litertlm /sdcard/Android/data/com.vakyam.bolna/files/
```

*(Set `LOCAL_LLM_ENABLED = true` in [`GemmaManager.kt`](app/src/main/java/com/demo/opencv/AI/GemmaManager.kt#L514) when running local 2B inference.)*

### 3. Push offline Whisper ASR (~150 MB, optional)

```bash
mkdir -p Models/asr && cd Models/asr
curl -L -O https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-base.tar.bz2
tar -xjf sherpa-onnx-whisper-base.tar.bz2 --strip-components=1 --wildcards \
    '*/base-encoder.int8.onnx' '*/base-decoder.int8.onnx' '*/base-tokens.txt'
adb push base-encoder.int8.onnx base-decoder.int8.onnx base-tokens.txt \
    /sdcard/Android/data/com.vakyam.bolna/files/models/asr/
```

> Without Gemma pushed, Vakyam speaks complete sentences via `fallbackSentence()`; without Whisper pushed, it uses Android's system recogniser when online.

---

## Running

| Command | Purpose |
| :--- | :--- |
| `.\gradlew.bat :app:assembleDebug` | Build debug APK (`app/build/outputs/apk/debug/`) |
| `.\gradlew.bat :app:assembleRelease` | Build release APK (`app/build/outputs/apk/release/`) |
| `.\gradlew.bat :app:installDebug` | Build and install on connected phone |
| `.\gradlew.bat :app:testDebugUnitTest` | Run all **404** JVM unit tests (`46` files) |
| `.\gradlew.bat :app:connectedDebugAndroidTest` | Run on-device Gemma inference instrumentation test |

---

## Feature matrix

| Capability | Letter-by-letter gaze | Ambiguous keyboard | **Ambiguous + LLM** | Blink keyboard (`Spell`) | **Bolna 2-Way Call** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Input** | 6 eye gestures | 6 eye gestures | 6 eye gestures | Blink only | Yes/No or Talk gaze |
| **Gestures per letter** | 2 | 1 | 1 (fewer words) | Row/col scan | Real-time reply |
| **Full-sentence expansion** | — | — | **Yes (Gemma 4 + fallback)** | — | **Yes (11 languages)** |
| **Uses caregiver context** | — | — | **Yes** | — | **Yes (live captions)** |
| **Works offline** | Yes | Yes | Yes | Yes | Demo mode / PSTN online |

---

## Testing

All vision, dwell, sensor, dictionary, blink, live-bridge, and Bolna payload logic is decoupled from Android views using injected clocks and transports:

- **404 / 404 JVM unit tests passing** in `5.226 s` across **46 test files** under [`app/src/test/`](app/src/test/java/com/demo/opencv) (`.\gradlew.bat :app:testDebugUnitTest`).
- **Transit simulation:** `TransitRobustGazeIntegrationTest` and `ProfessionalTransitCalibrationHarnessTest` test synthetic vibration and IMU shock suppression.
- **Bolna live relay & call flow tests:** `BolnaLiveBridgeTest`, `BolnaManagerTest`, `BolnaPayloadsTest`, `BolnaCatalogTest`, `FacialToneTest`, and `YesNoQuestionTest`.

---

## Architecture docs

- **Telephony & Live Relay Architecture:** [`docs/architecture/telephony.md`](docs/architecture/telephony.md)
- **Adaptive Sensor Safeguards Architecture:** [`docs/architecture/sensors.md`](docs/architecture/sensors.md)
- **Live Relay Server & Container:** [`tools/bolna_live_relay.py`](tools/bolna_live_relay.py) · [`Dockerfile`](Dockerfile)

---

## Acknowledgements

- **Google** — Gemma, LiteRT-LM, and ML Kit Face Detection.
- **Bolna AI & Sarvam AI** — 2-way multilingual voice telephony (`saaras:v4` / `bulbul:v3`).
- **OpenCV** — Android SDK 4.7.0 vendored under [`opencv/`](opencv).
- **k2-fsa / sherpa-onnx** & **OpenAI Whisper** — offline speech recognition.
- **Casiez, Roussel & Vogel** — *1€ Filter* (ACM CHI 2012).
- **PhilJay / MPAndroidChart** — charts on the Data screen.

---

## License

No root `LICENSE` file has been added to this repository yet. Third-party components retain their respective licences: OpenCV and dependencies under [`opencv/etc/licenses/`](opencv/etc/licenses), `sherpa-onnx` under Apache 2.0, and Gemma under Google's Gemma Terms of Use.

<div align="center">
<br/>
<sub><b>Vakyam 2.0</b> · <a href="https://vakyam.duckdns.org">vakyam.duckdns.org</a> · Gaze → Keywords → Sentence → Voice &amp; 2-Way Call</sub>
</div>
