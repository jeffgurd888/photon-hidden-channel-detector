cd your-repo-name

cat > README.md <<'EOF'
# Photon Hidden Channel Detector

> A synthetic benchmark and detector for deliberately embedded optical hidden signals.  
> **This project does not claim that hidden optical signals can influence human cognition.**

---

## ⚠️ Do No Harm to Society

**This project is intended solely for research, education, and legitimate signal‑processing demonstrations. It must not be used to manipulate, deceive, or harm individuals or society. The author assumes no responsibility for misuse. By using this code, you agree to these terms.**

---

## 🧠 Concept

Six televisions display visually identical content. Three have a hidden known signal injected.

| Screen | Content |
|--------|---------|
| TV1    | Ordinary video |
| TV2    | Ordinary video |
| TV3    | Ordinary video + hidden signal |
| TV4    | Ordinary video |
| TV5    | Ordinary video + hidden signal |
| TV6    | Ordinary video + hidden signal |

The detector performs temporal/spectral decomposition:

\[
I(x,y,t) \rightarrow I(x,y,f,\lambda,\theta)
\]

and looks for common modulations across screens.

## 📐 Theory

The hidden signal is modelled as:

\[
I_{\text{encoded}}(x,y,t) = I_{\text{base}}(x,y,t) + \alpha \cdot S(t) \cdot M(x,y)
\]

Detection uses the Fourier transform of the mean temporal trace:

\[
C(f) = \left| \sum_t \mu(t) e^{-i 2\pi f t} \right|
\]

Cross‑screen similarity is computed via normalized spectra.

## 🧪 Six-Screen Benchmark

A controlled test: inject known signals into TV3, TV5, TV6, then run the detector blind and check if it flags exactly those three screens.

---

## ☕ Donation

If you found this idea useful, you can support the developer:

**Cash App: `$Gurd888`**

Donations are optional and appreciated.

---

## 📜 License

- **Code:** MIT License  
- **Mathematical formalization:** Apache License 2.0 (Lean/Mathlib compatible)

See `LICENSE` file for details.

---

## ⚠️ Important Boundary

This repo **demonstrates** detection of deliberately embedded hidden optical signals in synthetic video.  
It does **not** prove any effect on human cognition, nor that such signals exist in ordinary light.

EOF

git add README.md
git commit -m "Add README with Do No Harm, math, and donation note"
git push origin main   # or master, depending on your default branch