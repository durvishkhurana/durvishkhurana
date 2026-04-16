### Hi, I'm Durvish 👋

I make computers do useful things — mostly involving models that learn, systems that scale, and the occasional wearable that reads your stress levels in real time.

> **Currently:** 3rd year ENC @ Thapar (2027) · open to SDE / ML roles

---

My work lives at the intersection of ML systems and real infrastructure. I built a federated learning platform that runs across heterogeneous hardware, a multimodal stress detector deployed on GCP with an ESP32 on your wrist, and spent a month automating officer posting workflows for the Indian Army in an air-gapped environment with zero room for error.

I also write papers — two as first author, one in IEEE and one in Wiley. And I've represented India in chess internationally twice, which has nothing to do with code but explains why I'm annoyingly patient with debugging.

---

**`2`** first-author papers &nbsp;·&nbsp; **`94%`** AUC on SafeSpace &nbsp;·&nbsp; **`170+`** papers reviewed &nbsp;·&nbsp; **`8.89`** CGPA

---

## Projects

### [IdleFL — Federated Learning over idle hardware](https://idle-fl-frontend.vercel.app/)

Most FL research assumes clean, uniform devices. IdleFL doesn't. It coordinates model training (CNN, logistic, linear) across whatever hardware is available — CUDA, MPS, or plain CPU — scoring devices by their actual compute headroom and routing work accordingly. FedAvg aggregation, fault tolerance via heartbeat.

`PyTorch` `Socket.IO` `FedAvg` `Python`

> 📄 Published · IEEE IATMSI 2026

---

### [SafeSpace — stress detection that actually runs](https://safespaceai.vercel.app)

Not a notebook. A deployed system on GCP — FastAPI backend, React frontend, Docker, and an ESP32 on your wrist. Fuses physiological signals, voice, and self-report into a multimodal ensemble hitting 94% AUC, with sub-250ms inference. SHAP and LIME explanations surface directly in the UI so the model doesn't just predict — it explains.

`FastAPI` `React` `Docker` `GCP` `ESP32` `SHAP` `LIME`

---

## Papers

**[IdleFL: A Hybrid P2P Distributed Computing Platform for Privacy-Preserving ML using Idle Resource Harvesting](https://doi.org/10.1109/IATMSI68868.2026.11466125)**
First author · IEEE IATMSI 2026

**[Explainable AI in Cancer Care: A Domain-Wise Review](https://doi.org/10.1111/exsy.70238)**
First author · Expert Systems, Wiley · March 2026 · 170+ papers synthesized

---

## Stack

```
ML / AI      PyTorch · TensorFlow · SHAP · LIME · Grad-CAM · Federated Learning (FedAvg)
Backend      FastAPI · Node.js · Express · Flask · WebSockets (Socket.IO)
Frontend     React · Vite · Tailwind CSS
Infra        Docker · GCP · Vercel · Render
Databases    PostgreSQL · MongoDB · Redis · Prisma ORM
Languages    Python · C++ · JavaScript
Hardware     ESP32 · Linux
```

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-durvishkhurana-blue?style=flat&logo=linkedin)](https://linkedin.com/in/durvishkhurana)
[![Email](https://img.shields.io/badge/Email-durvishkhurana60%40gmail.com-red?style=flat&logo=gmail)](mailto:durvishkhurana60@gmail.com)
