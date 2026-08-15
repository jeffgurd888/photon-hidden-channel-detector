#!/bin/bash

# =====================================================
# Photon Hidden Channel Detector - Automated Repo Setup
# =====================================================

set -e  # Exit on any error

REPO_NAME="photon-hidden-channel-detector"
echo "Creating repository: $REPO_NAME"

# Create main project folder
mkdir -p "$REPO_NAME"
cd "$REPO_NAME"

# Create directory structure
mkdir -p src/photon_hidden_channel_detector/{data,detection,decoding,evaluation,reports}
mkdir -p tests notebooks configs results

# Create empty __init__.py files
touch src/__init__.py
touch src/photon_hidden_channel_detector/__init__.py
touch src/photon_hidden_channel_detector/data/__init__.py
touch src/photon_hidden_channel_detector/detection/__init__.py
touch src/photon_hidden_channel_detector/decoding/__init__.py
touch src/photon_hidden_channel_detector/evaluation/__init__.py
touch src/photon_hidden_channel_detector/reports/__init__.py
touch tests/__init__.py

# Create placeholder Python files (can be filled later)
cat > src/photon_hidden_channel_detector/data/synthetic_video.py <<'EOF'
# Placeholder for synthetic video generation
EOF

cat > src/photon_hidden_channel_detector/data/hidden_encoder.py <<'EOF'
# Placeholder for hidden signal encoder
EOF

cat > src/photon_hidden_channel_detector/data/dataset.py <<'EOF'
# Placeholder for dataset handling
EOF

cat > src/photon_hidden_channel_detector/detection/temporal_fft.py <<'EOF'
# Placeholder for temporal FFT detection
EOF

cat > src/photon_hidden_channel_detector/detection/color_channel.py <<'EOF'
# Placeholder for color channel analysis
EOF

cat > src/photon_hidden_channel_detector/detection/spatial_frequency.py <<'EOF'
# Placeholder for spatial frequency analysis
EOF

cat > src/photon_hidden_channel_detector/detection/cross_screen.py <<'EOF'
# Placeholder for cross-screen similarity
EOF

cat > src/photon_hidden_channel_detector/detection/detector.py <<'EOF'
# Placeholder for main detector
EOF

cat > src/photon_hidden_channel_detector/decoding/demodulate.py <<'EOF'
# Placeholder for demodulation
EOF

cat > src/photon_hidden_channel_detector/decoding/sequence_decode.py <<'EOF'
# Placeholder for sequence decoding
EOF

cat > src/photon_hidden_channel_detector/evaluation/metrics.py <<'EOF'
# Placeholder for evaluation metrics
EOF

cat > src/photon_hidden_channel_detector/evaluation/benchmark.py <<'EOF'
# Placeholder for six-screen benchmark
EOF

cat > src/photon_hidden_channel_detector/reports/plot.py <<'EOF'
# Placeholder for plotting
EOF

# Create .gitignore
cat > .gitignore <<'EOF'
__pycache__/
*.py[cod]
*.so
.Python
env/
venv/
.venv/
build/
dist/
*.egg-info/
.pytest_cache/
.mypy_cache/
.DS_Store
results/*.json
*.png
*.jpg
*.npz
EOF

# Create pyproject.toml
cat > pyproject.toml <<'EOF'
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "photon-hidden-channel-detector"
version = "0.1.0"
description = "Synthetic benchmark and detector for deliberately embedded optical hidden signals."
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
authors = [{ name = "Your Name", email = "your.email@example.com" }]
dependencies = [
    "numpy>=1.24",
    "scipy>=1.10",
    "matplotlib>=3.7",
    "pyyaml>=6.0"
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "jupyter",
    "ipykernel"
]

[tool.setuptools.packages.find]
where = ["src"]
EOF

# Create LICENSE (MIT)
cat > LICENSE-MIT <<'EOF'
MIT License

Copyright (c) 2026 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
EOF

# Create LICENSE-APACHE (Apache 2.0) for math formalization
cat > LICENSE-APACHE <<'EOF'
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
EOF

# Create a combined LICENSE file explaining dual licensing
cat > LICENSE <<'EOF'
This project is dual-licensed:

1. Code (software): MIT License (see LICENSE-MIT)
2. Mathematical formalization / documentation: Apache License 2.0 (see LICENSE-APACHE)

You may choose which license applies to which part of the repository.
EOF

# Create README.md with full content
cat > README.md <<'EOF'
# Photon Hidden Channel Detector

> A synthetic benchmark and detector for deliberately embedded optical hidden signals.
>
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
# photon-hidden-channel-detector