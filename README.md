# Hi there 👋, I'm Abhishek Chandra

Computer Science major at UC, building intelligent systems at the intersection of production software engineering and computer vision research.

## 🔧 Currently Working On

### 🚁 AeroSense: Acoustic Drone Fault Detection | Senior Design, UC Applied Autonomy Lab
<img src="https://raw.githubusercontent.com/AbhiChanGit/AbhichanGit/main/assets/aerosense_logo.png" alt="AeroSense logo" width="360">

A pre-flight diagnostic station for quadcopters: the drone sits in a test stand, each motor spins at set throttles, microphones and accelerometers on every arm record, and a model returns **Safe to Fly** or **Fault Detected** before takeoff. Team of three; I own the ML and data side.
* **Test design:** Wrote the test plan and ran the sensor-placement study that picked the mic and accelerometer positions (2 of 8 candidates) used on all four arms.
* **Detection:** Built a healthy-only anomaly detector (Mahalanobis distance on mic and vibration spectra, scikit-learn) that caught **86%** of seeded motor and propeller faults on held-out test setups.
* **Real time:** Wrote the live detector that scores the ESP32 sensor streams and returns a verdict per throttle condition, validated by replaying recorded sessions; live rig testing is in progress.
* Next (Spring 2027): on-board inference and a verdict hook into the PX4 autopilot.

## 🧪 Previous Initiatives & Research Projects

### 👁️ Byte: Hands-Free Computer Control | [Rai1975/byte](https://github.com/Rai1975/byte) | 🥇 First Place, MakeUC 2026
Control a computer with your eyes, jaw and voice, built in a weekend at UC's hackathon.
* Built the webcam-only eye-tracking cursor (MediaPipe face landmarks, 13-point calibration, One Euro smoothing) and talk detection.
* Built the Arduino jaw-tap clicker with a tap-driven action menu, and integrated the team's Whisper + Claude voice agent.

### 📱 Android Automated Bug Reproduction Framework (`REBL`)
Worked with a research team validating and expanding **REBL**, an end-to-end, LLM-powered framework that automatically reproduces Android crash and non-crash functional bugs using raw textual report descriptions.
* **Focus:** Tested bug reproduction robustness across varying physical device matrices, OS configurations, and edge environment constraints.
* **Technical Footprint:** Evaluated feedback-driven context prompts against UI Automator2 structures to optimize multi-action sequence executions and circumvent traditional token threshold limitations.

### 🤖 Local RAG Enterprise Engine | [UC-Intelligence-Hub](https://github.com/UC-International-AI-Lab/UC-Intelligence-Hub/tree/dev)
* Architected a fully localized Retrieval-Augmented Generation (RAG) platform using **FastAPI**, **LangChain**, and **ChromaDB** to parse and query university partnership records securely.
* Embedded an asynchronous SharePoint REST pipeline wrapped in Microsoft Entra ID authentication and coupled it with FlashRank document rerank algorithms to suppress LLM hallucination indexes.

### 🏃 Biomechanical Kinematics & Signal Processing | [GripForce-LoadForce](https://github.com/UCAHPNLab/GripForce-LoadForce) | [QTM-Realtime-Kinematics](https://github.com/UCAHPNLab/qtm-realtime-kinematics)
* **Data Transformation:** Developed Python data transformation utilities to handle biomechanical signal data extraction, structuring time-series multi-sensor load distributions for force resistance analysis.
* **Real-Time Streaming:** Built real-time asynchronous streaming scripts using `qtm-rt` to intercept live 3D marker coordinate trajectories directly from **Qualisys Track Manager**, mapping continuous hip and knee sagittal angles on the fly using vector dot-product geometry.

### 🫀 Deep Learning Cardiac Segmentation | Computer Vision
* Built and optimized deep 3D multi-class **UNET segment models** utilizing the **MONAI** framework to map structural heart features, achieving an average **0.88 Dice coefficient score** and removing manual slicing latency bottlenecks.
* Configured pipeline preprocessing criteria and experimented with zero-shot segmentation leveraging Meta’s Segment Anything Model (SAM 2) to accelerate diagnostic testing loops.

---

📬 Let's collaborate!
- 💼 LinkedIn: [linkedin.com/in/abhishekchandra123](http://www.linkedin.com/in/abhishekchandra123)
- 📧 Academic Email: [chandra6@mail.uc.edu](mailto:chandra6@mail.uc.edu) 
