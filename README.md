# ⚡ Adaptive TinyML Compression Framework

<div align="center">

<a href="https://github.com/Venom09-z/Adaptive-TinyML-Compression">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:101B35,50:283B70,100:7655A6&height=190&section=header&text=ADAPTIVE%20TINYML&fontSize=42&fontColor=FFFFFF&fontAlignY=42&desc=Reinforcement%20Learning%20%C3%97%20Knowledge%20Distillation&descSize=16&descAlignY=65&animation=fadeIn" width="100%" />
</a>

**Making Deep Learning models smaller, faster and deployment-aware.**

<br/>

<img src="https://img.shields.io/badge/DOMAIN-TinyML-6C63FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/FRAMEWORK-TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/RL-PPO-8B5CF6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STATUS-Research%20Prototype-16A085?style=for-the-badge"/>

</div>

---

## ◈ The Idea

Can a neural network become significantly smaller without sacrificing too much predictive performance?

This project develops an **adaptive multi-objective TinyML compression framework** combining Knowledge Distillation, structured width reduction, quantization and PPO-based configuration selection.

The goal is to balance three competing deployment objectives:

`Model Accuracy` · `Model Size` · `Inference Latency`

## ◈ Framework Architecture

```mermaid
flowchart TD
    A["Garbage Classification Dataset"] --> B["Teacher Model Training"]
    B --> C["Knowledge Distillation"]
    C --> D["TinyDSCNN Student"]
    D --> E["Structured Width Compression"]
    E --> F["FP16 / INT8 Quantization"]
    F --> G["Candidate Evaluation"]
    G --> H["Pareto Analysis"]
    H --> I["PPO Adaptive Selection"]
    I --> J["Selected TinyML Configuration"]
    J --> K["Final Evaluation"]
```

<div align="center">

<img src="https://img.shields.io/badge/TEACHERS-EfficientNetB0%20%7C%20ResNet50%20%7C%20MobileNetV3-263B63?style=flat-square"/>
<img src="https://img.shields.io/badge/STUDENT-TinyDSCNN-7655A6?style=flat-square"/>
<img src="https://img.shields.io/badge/QUANTIZATION-FP16%20%7C%20INT8-168B85?style=flat-square"/>

</div>

## ◈ Key Results

<div align="center">

| **73.49%** | **71.94%** | **0.093 MB** | **1.713 ms** |
|:---:|:---:|:---:|:---:|
| Test Accuracy | Test Macro F1 | TFLite Size | Median Latency |

</div>

### Selected Model — TinyDSCNN Width 0.75 FP16

| Metric | Result |
|:---|---:|
| Parameters | 40,066 |
| Parameter reduction | 40.64% |
| TFLite size reduction | 34.07% |
| Validation Macro F1 | 70.23% |
| Final Test Macro F1 | 71.94% |

<details>
<summary><b>📊 More experimental findings</b></summary>

- PPO mean reward: **0.7101**, compared with **0.6588** for the best fixed strategy in the initial comparison.
- PPO oracle match rate: **77.20%**.
- Width 0.75 INT8 achieved validation Macro F1 of **70.06%** with a 0.0719 MB model.
- Width 0.50 FP16 achieved a median latency of approximately **0.939 ms**, with a lower Macro F1 of **65.31%**.

</details>

## ◈ Research Visuals

<div align="center">

### Experimental Dashboard

<img src="visualizations/TinyML_Expanded_Research_Dashboard.png" width="100%" alt="TinyML experimental research dashboard"/>

<br/><br/>

### Confusion Matrix

<img src="visualizations/TinyML_Final_confusion_matrix.png" width="75%" alt="Final model confusion matrix"/>

</div>

## ◈ Technology Stack

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/TFLite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/Stable--Baselines3-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Gymnasium-008C72?style=flat-square"/>
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/>

</div>

## ◈ Repository Structure

```text
Adaptive-TinyML-Compression/
│
├── results/             # Experimental CSV results
├── visualizations/      # Research plots and dashboards
├── models/              # Student, TFLite and PPO artifacts
├── TinyML_Research.ipynb
└── README.md
```

## ◈ Research Scope & Limitations

- PPO selects among six pre-evaluated compression configurations; it does not generate new neural network architectures.
- Inference latency was measured in the Kaggle environment, not on physical edge hardware.
- Physical energy consumption was not measured.
- Robustness experiments were conducted using the validation data.

## ◈ Explore the Project

<div align="center">

<a href="https://github.com/Venom09-z/Adaptive-TinyML-Compression/tree/main/results">
<img src="https://img.shields.io/badge/📈_EXPERIMENTAL_RESULTS-263B63?style=for-the-badge"/>
</a>
<a href="https://github.com/Venom09-z/Adaptive-TinyML-Compression/tree/main/visualizations">
<img src="https://img.shields.io/badge/📊_VISUALIZATIONS-7655A6?style=for-the-badge"/>
</a>
<a href="https://github.com/Venom09-z/Adaptive-TinyML-Compression/tree/main/models">
<img src="https://img.shields.io/badge/🧠_MODEL_ARTIFACTS-168B85?style=for-the-badge"/>
</a>

<br/><br/>

**Developed by Priyanka Panigrahi**

*Exploring the intersection of Deep Learning, Reinforcement Learning and Sustainable Edge AI.*

<a href="https://github.com/Venom09-z">GitHub Profile</a>

</div>
