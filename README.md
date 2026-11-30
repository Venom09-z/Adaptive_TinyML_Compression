# ⚡ Adaptive Multi-Objective TinyML Compression

### Sustainable Edge Intelligence using Reinforcement Learning & Knowledge Distillation

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/TFLite-Edge%20AI-blue?logo=google" />
  <img src="https://img.shields.io/badge/RL-PPO-purple" />
  <img src="https://img.shields.io/badge/Research-TinyML-success" />
</p>

## 🚀 Overview

An adaptive TinyML framework that combines **Knowledge Distillation (KD), structured model compression, quantization, and Proximal Policy Optimization (PPO)** to select compact neural network configurations for resource-constrained edge environments.

The framework balances three objectives:

- 🎯 Classification performance
- 📦 Model size
- ⚡ Inference latency

## 🧠 Proposed Workflow

```text
Dataset Preparation
        ↓
Teacher Model Training
        ↓
Knowledge Distillation
        ↓
TinyDSCNN Student Model
        ↓
Structured Width Compression
        ↓
FP16 / INT8 Quantization
        ↓
Pareto Analysis
        ↓
PPO-Based Adaptive Selection
        ↓
Final Evaluation
```

## 📊 Key Results

<p align="center">
  <strong>Selected Model: TinyDSCNN — Width 0.75 FP16</strong>
</p>

<table align="center">
  <tr>
    <td align="center">
      <h2>73.49%</h2>
      <sub>Test Accuracy</sub>
    </td>
    <td align="center">
      <h2>71.94%</h2>
      <sub>Test Macro F1</sub>
    </td>
    <td align="center">
      <h2>0.093 MB</h2>
      <sub>TFLite Size</sub>
    </td>
    <td align="center">
      <h2>1.713 ms</h2>
      <sub>Median Latency</sub>
    </td>
  </tr>
</table>

| Compression Metric | Improvement |
|---|---:|
| Parameters | 40.64% reduction |
| TFLite model size | 34.07% reduction |
| Validation Macro F1 | +2.38 percentage points |
| Median inference latency | 12.21% lower |

*Comparisons are against the baseline TinyDSCNN FP16 student. Latency was measured in the Kaggle runtime.*

## 🛠️ Tech Stack

`Python` · `TensorFlow/Keras` · `TensorFlow Lite` · `PyTorch` · `Stable-Baselines3` · `Gymnasium` · `NumPy` · `Pandas` · `Scikit-learn` · `Matplotlib`

## 📁 Repository Structure

```text
Adaptive-TinyML-Compression/
│
├── results/          # Experimental CSV results
├── visualizations/   # Research graphs and dashboards
├── models/           # PPO agent and compressed models
├── README.md
├── requirements.txt
└── TinyML_Research.ipynb
```

## 📈 Research Highlights

- Knowledge distillation using weighted hard-label and soft-label learning.
- Lightweight TinyDSCNN student architecture.
- Structured width reduction and FP16/INT8 quantization.
- Pareto-based multi-objective evaluation.
- PPO policy for adaptive selection among six evaluated configurations.
- Robustness testing under brightness, contrast, and Gaussian noise disturbances.

## ⚠️ Experimental Notes

Experiments were conducted using Kaggle. Latency represents software measurements, not dedicated edge-hardware benchmarks. Physical energy consumption was not measured. The PPO agent selects from pre-evaluated configurations rather than generating new architectures.

## 👩‍💻 Author

**Priyanka Panigrahi**

Computer Science & Engineering | AI/ML Research

[GitHub](https://github.com/Venom09-z)

---

<p align="center">
  <b>Building efficient AI for resource-constrained edge intelligence.</b>
</p>
