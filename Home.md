# AllyAAC Ecosystem Repository Analysis & Evolution Report

This document provides a comprehensive technical overview of the **AllyAAC** repository ecosystem (`D:\projects\aac\AllyAAC\`), detailing its evolution from the legacy **SensorCator** Android application into the modern **canonical multi-modal Augmentative and Alternative Communication (AAC) platform**, its multiplatform targets (Windows Desktop WPF/C#, PWA, Android), and its latest clinical gesture innovations.

---

## 1. Executive Summary & Platform Evolution

Originally prototyped as an Android research tool called **SensorCator** (app package `com.tanujn45.a11y`), the project has evolved into **AllyAAC**—a unified multi-modal multiplexing AAC ecosystem:

```
+----------------------------------------------------------------------------------------------------+
|                                    ALLYAAC ECOSYSTEM EVOLUTION                                     |
+----------------------------------------------------------------------------------------------------+
|                                                                                                    |
|  [LEGACY: SensorCator (2024-2025)]                  [MODERN: AllyAAC Ecosystem (2026)]             |
|  • Android-only Java prototype                      • Canonical Multi-Platform Source of Truth     |
|  • Basic K-Means + LCS matching                     • 6-Tier Unified Algorithm Engine (Tiers 0-3)  |
|  • Local CSV files & MP4 files                      • Modern W3C File System & Cloud Sync (v2.2.0) |
|  • Manual offline trimming                          • Real-Time Video-to-IMU Scrubber & Dataset    |
|  • Single-app silo                                  • Windows WPF (Edge WebView2) + PWA + Android  |
|                                                     • Research Fine-Tuning Cloud Exchange (AWS)    |
+----------------------------------------------------------------------------------------------------+
```

---

## 2. Multiplatform Workspace Architecture

The modern workspace unites four coordinated platforms from a single canonical UI source of truth:

```
D:\projects\aac\AllyAAC\
├── AllyAACUI/                 # [Canonical Source of Truth]
│   ├── index.html             # Full-screen multi-modal dashboard & Gesture Studio
│   ├── docs/                  # Architectural specs & clinical PRDs
│   ├── server.js              # Port 8085 live-reload development server
│   └── tests/                 # 60-test automated verification suite
│
├── AllyAAC-Windows/           # [Native Windows Desktop Host]
│   ├── AllyAACWPF/            # C# .NET 8 WPF application with Edge WebView2
│   ├── AllyAACSetup/          # WiX Toolset MSI installer packaging
│   ├── AllyAAC-wiki/          # Mirrored technical specifications & PRDs
│   └── allyaac_ui.html        # Synchronized native dashboard
│
├── AllyAAC-PWA/               # [Progressive Web App Target]
│   ├── manifest.webmanifest   # Modern PWA installation manifest
│   ├── sw.js                  # Offline cache-first Service Worker (v3.0.4)
│   └── index.html             # Offline client deployment
│
└── AllyAAC-Android/           # [Native Android Target]
    ├── app/src/main/          # Jetpack Android wrapper with CameraX & BLE
    └── app/src/main/assets/www_ally/index.html # Bundled web assets
```

---

## 3. Core Component & Architectural Layers

```mermaid
graph TD
    subgraph Multi-Modal Hardware & Ingestion
        MS[Movesense 2.0 9-DoF BLE @ 52Hz] -->|GATT SensorData MDS| JS_IMU[movesense.js / IMU Engine]
        CAM[Front RGB Camera @ 30 FPS] -->|WebRTC / CameraX| MP[Google MediaPipe 3D Keypoints]
        MIC[Audio Microphone] -->|SpeechRecognition API| SPEECH[Speech Subsystem]
    end

    subgraph Synchronization & Storage Layer
        JS_IMU --> SYNC[Timebase Synchronizer: performance.now()]
        MP --> SYNC
        SYNC --> SCRUB[Video-to-IMU Scrubber Workbench]
        SYNC --> FS[W3C File System Access API]
        FS -->|In-Place Auto-Save| CLOUD[Google Drive / OneDrive / iCloud Sync]
        FS --> IDB[IndexedDB Persistent Handle Store]
    end

    subgraph 6-Tier Unified Algorithm Engine
        SYNC --> T0[Tier 0: SW-RKPIC Kinematic Rules <0.1ms]
        SYNC --> T1[Tier 1: LCSS Sequence Matcher 5-15ms]
        SYNC --> T2A[Tier 2A: Masked MAE Transformer 15-30ms]
        SYNC --> T2B[Tier 2B: Triplet Metric Spasm Filter]
        SYNC --> T2C[Tier 2C: InfoNCE CPC Multi-Stroke]
        SYNC --> T3[Tier 3: Multimodal Cross-Attention Fusion]
    end

    subgraph User Presentation & AAC Action Dispatch
        T0 & T1 & T2A & T2B & T2C & T3 --> DISP[handleGestureTrigger]
        DISP --> TTS[Speech Synthesis: Browser Web Speech + Local ONNX]
        DISP --> MSG[Message Composer & Token Chips]
        DISP --> FLIP[180° Partner Screen Flip]
        DISP --> IPC[Native Host IPC: WPF WebView2 / Android]
    end
```

---

## 4. Key Workflows & Recent Innovations (October 2026 Updates)

### A. Modern File System Access & Local Cloud Synchronization
* **W3C File System Access API (`showDirectoryPicker`)**: Communicators and clinicians can connect local or OS-synced folders (**Google Drive**, **Microsoft OneDrive**, or **iCloud Drive**).
* **In-Place Persistence**: Calibrated gesture parameters and thresholds save directly to `allyaac_gestures.gesturepkg` (Package Specification v2.2.0) without triggering browser download bars, allowing automatic synchronization across caregiver devices.
* **Persistent Handle Storage**: Uses browser IndexedDB (`allyaac_filesystem_store`) to retain folder access across reloads without prompting repeatedly for permissions.
* **Auto-Discovery**: Automatically scans newly mounted folders for existing packages and offers one-click restoration.

### B. Video-to-IMU High-Resolution Synchronization
* **Timebase Equations**: Links 30 FPS camera frames ($\sim 33.3\text{ ms}$ interval) to 50/52 Hz IMU sensor packets ($\sim 19.2\text{--}20.0\text{ ms}$ interval) using `performance.now()` monotonic hardware clocks.
* **Hermite Spline Interpolation**: Interpolates spatial keypoints onto a unified 50 Hz temporal grid.
* **Bi-directional Scrubber**: Clinicians can drag the timeline playhead to scrub video frames and IMU waveforms simultaneously with sub-millisecond stepping ($\pm 1\text{ frame}$ at 33 ms).
* **Multi-Modal Dataset Bundler**: Exports synchronized `.json` telemetry packets and `.webm` video clips for clinical benchmarking.

### C. 6-Tier Gesture Recognition Engine
The platform addresses diverse motor profiles across six mathematical paradigms:
1. **Tier 0 (SW-RKPIC)**: Sliding-Window Rule-Based Kinematic Peak & Inclinometry state machine ($< 0.1\text{ ms}$ latency, zero training).
2. **Tier 1 (LCSS Matcher)**: Symbolic string longest common subsequence matching using 20 K-Means centroids ($5\text{--}15\text{ ms}$).
3. **Tier 2A (Masked MAE)**: Deep 1D-CNN transformer micro-motion reconstruction for users with severely restricted Range of Motion ($15\text{--}30\text{ ms}$).
4. **Tier 2B (Triplet Metric Hypersphere)**: Contrastive hypersphere margin filter designed specifically to reject involuntary spasticity, athetoid tone, and tremor spasms ($15\text{--}30\text{ ms}$).
5. **Tier 2C (InfoNCE CPC)**: Autoregressive predictive coding for continuous, multi-stroke movements ($20\text{--}40\text{ ms}$).
6. **Tier 3 (Multimodal Fusion)**: Deep cross-attention combining 50 Hz IMU telemetry with 30 FPS MediaPipe 3D hand keypoints ($35\text{--}50\text{ ms}$, $> 98\%$ false-positive rejection).

### D. AWS Research Fine-Tuning Exchange
* **Informed Consent & PII Scrubbing**: Communicators voluntarily opt in to send anonymized gesture telemetry to the research team. Names, IP addresses, and identifying notes are stripped; salted `subjectUuid` tokens preserve privacy.
* **Serverless AWS Backend**: AWS API Gateway, S3 pre-signed upload URLs, and SQS queue workers running on EC2 Spot (`g5.xlarge` / `g6.xlarge` NVIDIA A10G/L4 GPUs).
* **Quantized Delivery**: Returns fine-tuned, dynamic INT8 ONNX models ($< 4.0\text{ MB}$) directly into the client's WebGPU/WASM runtime.

### E. 6-Channel Kinematic Waveform Scrubber & Settings Diagnostic Inspector (`Alt + D`)
* **6-Channel Dual-Axis Waveform Canvas**: Plots **Pitch** ($\theta$), **Roll** ($\phi$), **Sway** ($A_{y,\text{dyn}}$), **Magnitude Shock** ($||M|-9.8|$), **Surge** ($A_x$), and **Heave** ($A_{z,\text{dyn}}$) in real time at 50 Hz alongside an interactive frame-by-frame scrubber (`⏮ -1F`, `⏭ +1F`, `1.0x/0.5x/0.25x`, `🔁 Loop`).
* **6-Direction 3D Spatial Reach**: Decomposes limb movement into **Upward**, **Downward**, **Forward**, **Backward**, **Left**, and **Right** excursions (cm) plus a composite 3D Euclidean vector.
* **Settings 6-Point Diagnostic Checklist (`#tab-pane-diagnostics` / `Alt + D`)**: Built-in real-time telemetry inspector validating (1) 50 Hz stream clock & source pipe, (2) GSP `0x02` multi-sample unpacking & $G \leftrightarrow \text{m/s}^2$ scale normalization, (3) 3D $\text{atan2}$ inclinometry bounds, (4) 3D gravity-compensated dynamic forces ($g_y = g\cos\theta\sin\phi$, $g_z = g\cos\theta\cos\phi$), (5) 6-direction spatial reach solver, and (6) waveform canvas & scrubber state, with one-click **`⚡ Test 6-Ch Sweep`** and **`🔧 Auto-Fix & Tare`**.

---

## 5. Architectural Comparison: Legacy SensorCator vs. Modern AllyAAC

| Dimension | Legacy SensorCator Android (2024-2025) | Modern AllyAAC Multiplatform (October 2026) |
| :--- | :--- | :--- |
| **Target OS / Environment** | Android only (Java, minSdkVersion 26) | Cross-platform: Web/PWA, Windows 10/11 (C# WPF), Android |
| **UI Architecture** | Native XML Activities & Fragments | High-contrast Catppuccin web UI (WCAG 2.2 AAA compliant) |
| **IMU Ingestion** | RxBleClient + Movesense Android MDS SDK | Web Bluetooth GATT + C# BLE + Native MDS SDK |
| **Vision Tracking** | Background CameraX MP4 video recording | Real-time 21 3D Hand Landmarks (MediaPipe) & 478 Face Mesh |
| **Gesture Models** | Weka SimpleKMeans + LCS string matching | 6 Tiers: SW-RKPIC, LCSS, Masked MAE, Triplet, InfoNCE, Cross-Attn |
| **Spasm Immunity** | None (spasms trigger false positive LCS matches) | ⭐ Superior: Triplet Loss Negative Margin & 1€ Tremor Filters |
| **Storage & Sync** | Local app-specific CSV files (`master.csv`) | W3C File System Access API + Google Drive / OneDrive / iCloud |
| **Video/IMU Alignment** | Post-hoc manual video trimming | Real-time interactive timeline scrubber & synchronized playhead |
| **Model Fine-Tuning** | Static manual weights | AWS GPU serverless fine-tuning pipeline + INT8 ONNX export |

---

## 6. Product Requirements Documents (PRD) Index

All canonical architecture specifications and clinical PRD documents are mirrored directly in this repository wiki:

| Document | Target Area & Topic | Clinical & Architecture Focus |
| :--- | :--- | :--- |
| **[MOVEMENT_CALCULATIONS.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/MOVEMENT_CALCULATIONS.md)** | 6-Ch Waveform, 3D Reach & Diagnostics | 3D gravity compensation, 6-direction reach math, and Settings 6-Point Diagnostic Checklist (`Alt + D`) |
| **[GESTURE_STUDIO_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/GESTURE_STUDIO_PRD.md)** | Gesture Studio & 6 Tiers | Multi-tier algorithm engine (SW-RKPIC, LCSS, MAE, Triplet, InfoNCE, Cross-Attention) |
| **[MODERN_FS_CLOUD_FINETUNING_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/MODERN_FS_CLOUD_FINETUNING_PRD.md)** | Modern Storage & AWS Pipeline | W3C File System Access API, cloud folder sync, and opt-in research fine-tuning pipeline |
| **[AWS_CLOUD_FINETUNING_BACKEND_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/AWS_CLOUD_FINETUNING_BACKEND_PRD.md)** | AWS Cloud Architecture (Syed) | Serverless API Gateway, S3 staging, SQS queue, and EC2/SageMaker GPU worker |
| **[FRONTEND_POC_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/FRONTEND_POC_PRD.md)** | Frontend Zero-Cost PoC | $0 tooling for testing cloud sync, consent dialogs, and mock ONNX runtime |
| **[SPASTIC_HAND_CAMERA_RECOGNITION_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/SPASTIC_HAND_CAMERA_RECOGNITION_PRD.md)** | Camera Hand Vision & Spasticity | Adaptive 1€ tremor filter, flexor spasm shock gates, and personalized range-of-motion |
| **[MULTIMODAL_CAMERA_IMU_FUSION_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/MULTIMODAL_CAMERA_IMU_FUSION_PRD.md)** | Vision + 9-DoF IMU Fusion | Dual-stream timebase synchronization, cross-modal verification, and 98% spasm rejection |
| **[FACIAL_HEAD_GESTURE_CAMERA_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/FACIAL_HEAD_GESTURE_CAMERA_PRD.md)** | Facial Expressions & Head Pose | 478 3D landmarks, 52 FACS blendshapes, oromandibular dystonia filters, wink dwell gating |
| **[MULTIMODAL_FACE_HEAD_IMU_FUSION_PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/MULTIMODAL_FACE_HEAD_IMU_FUSION_PRD.md)** | Cranial Vision + Head-Mounted IMU | Vehicular wheelchair vibration cancellation, fatigue tracking, and optical-inertial sync |
| **[PRD.md](file:///D:/projects/aac/AllyAAC/AllyAAC-Windows/AllyAAC-wiki/PRD.md)** | Core Foundation PRD | Initial baseline architecture and MVP clinical requirements |
