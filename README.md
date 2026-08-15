#!/bin/bash
set -e

# Ensure we are in a git repo
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    echo "❌ Not a git repository. Run from the repo root."
    exit 1
fi

cat > README.md <<'EOF'
<p align="center">
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/python-3.10+-blue" alt="Python">
  <img src="https://img.shields.io/badge/license-MIT%20%2B%20Apache%202.0-orange" alt="License">
</p>

<h1 align="center">🔦 Photon Hidden Channel Detector</h1>
<p align="center">
  <em>A synthetic benchmark and detector for deliberately embedded optical hidden signals.</em>
</p>

---

## 🧭 Why This Exists

We asked a simple question:

> **If someone deliberately hid information inside video – below what the eye can see – could a computer detect it?**

This project answers that question with **controlled synthetic experiments**, not speculation.  
It is a **signal‑processing playground** where we can test, break, and improve detection algorithms.

---

## ⚠️ Do No Harm to Society

> **This project is intended solely for research, education, and legitimate signal‑processing demonstrations. It must not be used to manipulate, deceive, or harm individuals or society. The author assumes no responsibility for misuse. By using this code, you agree to these terms.**

---

## 🧪 The Six‑Screen Experiment

Imagine six televisions showing the same ordinary video.  
Three of them also carry a hidden signal, invisible to the naked eye.

| Screen | Content |
|--------|---------|
| TV1    | Ordinary video |
| TV2    | Ordinary video |
| TV3    | Ordinary video + **hidden signal** 🕵️ |
| TV4    | Ordinary video |
| TV5    | Ordinary video + **hidden signal** 🕵️ |
| TV6    | Ordinary video + **hidden signal** 🕵️ |

The detector receives the video stream `I(x,y,t)` and performs:

\[
I(x,y,t) \rightarrow I(x,y,f,\lambda,\theta)
\]

Then it searches for:

- ⏱ Temporal modulation  
- 🎨 Color‑channel anomalies  
- 🌌 Spatial‑frequency patterns  
- 🔄 Cross‑screen synchronization  
- 📡 Repeated frequency signatures  

If it flags **exactly** TV3, TV5, and TV6, we have demonstrated blind detection of a hidden optical channel.

---

## 📐 Mathematical Foundation

### Hidden Signal Model

The hidden modulation is injected as a small temporal perturbation:

\[
I_{\text{encoded}}(x,y,t) = I_{\text{base}}(x,y,t) + \alpha \cdot S(t) \cdot M(x,y)
\]

Where:

- `α` – modulation depth (below visual threshold)  
- `S(t)` – hidden temporal signal (e.g., sine wave or bit sequence)  
- `M(x,y)` – optional spatial mask  

Example hidden signal:

\[
S(t) = A \sin(2\pi f t + \phi)
\]

or a digital bit sequence:

\[
101101001011\ldots
\]

### Detection via Spectral Analysis

We compute the global temporal trace:

\[
\mu(t) = \frac{1}{HWC} \sum_{x,y,c} I(x,y,t,c)
\]

Then its Fourier transform:

\[
C(f) = \left| \sum_t \mu(t) e^{-i 2\pi f t} \right|
\]

Screens sharing the same hidden modulation will show a common spectral peak:

\[
C_1(f) \approx C_2(f) \approx C_3(f)
\]

### Cross‑Screen Similarity

Each screen’s spectrum is normalised:

\[
\hat{S}_i(f) = \frac{|F_i(f)|}{\|F_i(f)\|}
\]

Pairwise similarity is then:

\[
M_{ij} = \langle \hat{S}_i, \hat{S}_j \rangle
\]

High similarity → likely hidden channel.

---

## 🚀 Quick Start

```bash
git clone https://github.com/your-username/photon-hidden-channel-detector.git
cd photon-hidden-channel-detector
pip install -e .