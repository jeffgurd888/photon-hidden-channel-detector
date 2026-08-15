#!/bin/bash

# =====================================================
# Automatic README integration and commit
# =====================================================

set -e  # stop on error

REPO_DIR=$(pwd)
echo "Running in: $REPO_DIR"

# Check if we are inside a git repo
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    echo "❌ Not a git repository. Please run this from the root of your repo."
    exit 1
fi

echo "Creating README.md with full content..."

cat > README.md <<'EOF'
# Photon Hidden Channel Detector

> A synthetic benchmark and detector for deliberately embedded optical hidden signals.  
> **This project does not claim that hidden optical signals can influence human cognition.**  
> It only asks: *If such a signal were deliberately inserted into video, could a computational system detect it?*

---

## ⚠️ Do No Harm to Society

**This project is intended solely for research, education, and legitimate signal‑processing demonstrations. It must not be used to manipulate, deceive, or harm individuals or society. The author assumes no responsibility for misuse. By using this code, you agree to these terms.**

---

## 🧠 Concept

Imagine six televisions displaying visually identical content.

| Screen | Content |
|--------|---------|
| TV1    | Ordinary video |
| TV2    | Ordinary video |
| TV3    | Ordinary video + hidden known signal |
| TV4    | Ordinary video |
| TV5    | Ordinary video + hidden known signal |
| TV6    | Ordinary video + hidden known signal |

The detector receives the camera stream:

\[
I(x,y,t)
\]

and performs a temporal/spectral decomposition:

\[
I(x,y,t) \rightarrow I(x,y,f,\lambda,\theta)
\]

It then looks for deliberately embedded structures:

- temporal modulation
- frame-to-frame patterns
- color-channel modulation
- spatial-frequency patterns
- polarization changes, if physically measured
- coded sequences
- synchronization between unrelated pixels
- repeated frequency signatures

---

## 📐 Theory

### Signal Model

For encoded screens, the hidden signal is injected as a small temporal modulation:

\[
I_{\text{encoded}}(x,y,t) =
I_{\text{base}}(x,y,t) + \alpha \cdot S(t) \cdot M(x,y)
\]

where:

- \( \alpha \) = modulation depth, below normal visual detectability  
- \( S(t) \) = hidden temporal signal, e.g. a sine wave or bit sequence  
- \( M(x,y) \) = optional spatial mask

For example:

\[
S(t) = A \sin(2\pi f t + \phi)
\]

or a digital sequence:

\[
101101001011\ldots
\]

### Detection

The detector extracts a global temporal trace:

\[
\mu(t) = \frac{1}{H W C} \sum_{x,y,c} I(x,y,t,c)
\]

Then computes the Fourier transform:

\[
C(f) = \left| \sum_t \mu(t) e^{-i 2\pi f t} \right|
\]

If multiple screens share the same hidden modulation, they should produce a common spectral signature:

\[
C_1(f) \approx C_2(f) \approx C_3(f)
\]

while unmodulated screens lack that signature.

### Cross-Screen Similarity

Each screen’s normalized spectrum is computed:

\[
\hat{S}_i(f) = \frac{|F_i(f)|}{\|F_i(f)\|}
\]

Then pairwise similarity is:

\[
M_{ij} = \langle \hat{S}_i, \hat{S}_j \rangle
\]

Screens sharing the same hidden channel should have higher similarity.

---

## 🧪 Six-Screen Benchmark

The benchmark is deliberately controlled:

1. Create ordinary synthetic video.
2. Inject a **known** hidden signal into three of the six screens.
3. Run the detector **blind**, without telling it which screens are encoded.
4. Check whether the detector flags exactly TV3, TV5, and TV6.

If the detector succeeds, we have demonstrated:

\[
\boxed{
\text{Known encoding} \rightarrow \text{blind detection} \rightarrow \text{blind decoding} \rightarrow \text{unknown encoding}
}
\]

This is a real signal-detection and decoding capability.  
It still says nothing about human cognition.

---

## 📁 Project Structure
