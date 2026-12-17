<div align="center">

# Hanne &nbsp;·&nbsp; AI / Embedded R&D Engineer

**Building computer vision that runs where the data is born — on the edge.**

From model research to quantization, compilation and on-device deployment.

📍 Da Nang, Vietnam &nbsp;·&nbsp; 🎓 AI @ FPT University (2027) &nbsp;·&nbsp; 🔬 Head of Research, ITSC Club

[![Email](https://img.shields.io/badge/Email-hannenoname@gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white)](mailto:hannenoname@gmail.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Hanne%20Huynh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hanne-huynh-046102377/)

</div>

---

## 👋 About

I'm an AI engineer who works across the whole edge-AI stack: **research → training → optimization → firmware-level integration → fleet operations**. I enjoy the hard last mile of ML — making a model accurate *and* fast, small and reliable on constrained hardware such as NVIDIA Jetson and Qualcomm QCS6490 (Hexagon NPU).

I usually act as technical lead or primary executor on small teams, owning a system from the first dataset audit to the deployed artifact.

## 🎯 What I work on

| Area | Focus |
|---|---|
| **Computer Vision R&D** | Object detection and attribute recognition (RF-DETR, YOLO, DINOv2 / SigLIP backbones), knowledge distillation, dataset curation and license tracking |
| **Edge AI deployment** | Quantization (PTQ/QAT), ONNX → TensorRT / QNN compilation, FP16/INT8 benchmarking, GStreamer video pipelines |
| **Embedded integration** | Camera pipelines (CSI, H.264/H.265), GPIO / firmware interfaces, resource-constrained runtime tuning |
| **MLOps for vision** | Reproducible Data → Train → Validate → Deploy → Monitor pipelines, model/data cards, registry and gating |
| **Systems / DevOps** | OTA updates, staged rollouts, fallback strategies, CI/CD for model artifacts |

## 🧪 Selected work

> Some work was done under NDA, so it is described at the architecture level.

- **Industrial safety CCTV analytics (PPE compliance)** — two-stage pipeline: RF-DETR person detection + DINOv2-based attribute classifier; passed the contractual accuracy KPI; DVC / MLflow tracked, exported for TensorRT FP16.
- **Edge AI platform on Qualcomm QCS6490** — design of a deployment framework for UAV payloads: automated quantize → compile → NPU offload, multi-model orchestration, OTA/fleet considerations.
- **Five-pipeline MLOps framework** — reusable detection and classification templates, data cards / model cards, registry-first workflow, baseline-comparison gates (PoC validated).
- **Research reproduction** — re-implementing recent vision papers and comparing my results against reported numbers (e.g. StereoINR).
- **Applied projects** — Vietnamese historical-document search engine, DeepLabv3+ on PASCAL VOC 2012, R-CNN vs YOLO comparison on the Varroa dataset.

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GStreamer](https://img.shields.io/badge/GStreamer-FF3131?style=flat-square&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white)
![W&B](https://img.shields.io/badge/Weights%20%26%20Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Models:** RF-DETR · YOLO · DINOv2 · SigLIP2 · DeepLabv3+
**Edge targets:** NVIDIA Jetson (TensorRT) · Qualcomm QCS6490 (QAIRT / AIMET / QNN, Hexagon HTP)
**Practices:** knowledge distillation · quantization · tracking (ByteTrack / BoT-SORT) · dataset governance

## 📌 Featured repositories

| Repo | What it is |
|---|---|
| [Historical-Search-Engine](https://github.com/hannehere/Historical-Search-Engine) | Vietnamese historical-document search with intelligent chunking |
| [Deeplabv3plus-pascal-voc-2012](https://github.com/hannehere/Deeplabv3plus-pascal-voc-2012) | DeepLabv3+ semantic segmentation on PASCAL VOC 2012 |
| [Varroa-Dataset-with-R-CNN-v-Yolo](https://github.com/hannehere/Varroa-Dataset-with-R-CNN-v-Yolo) | Benchmark of R-CNN vs YOLO families on the Varroa dataset |

*More edge-deployment and MLOps templates are being cleaned up for open source.*

## 🔭 Currently

- 🔬 Deepening on-device inference: INT8 quantization accuracy/latency trade-offs on NPUs
- 🧱 Turning my MLOps templates into a public, reusable reference repo
- 🌱 Open to **AI / Edge AI / Computer Vision engineering** roles

## 🤝 Let's talk

Edge AI, embedded vision, model optimization, or research collaboration — reach out by [email](mailto:hannenoname@gmail.com).

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=hannehere&style=flat-square&color=1f2937)

</div>
