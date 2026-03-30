markdown

# 🐉 BDH Explorer — Visualizing the Post-Transformer Brain

An interactive visualization tool for exploring the **Dragon Hatchling (BDH)** architecture — a post-transformer neural network that thinks in sparks, not floods.

> 🏆 Built for the BDH Hackathon · Path A: Visualization

---

## 🔗 Live Demo

👉 [Open BDH Explorer](./bdh_visualizer.html)

---

## 📌 What is BDH?

**BDH (Biological Dragon Hatchling)** is a post-transformer architecture introduced by Pathway that replaces dense matrix multiplications with a **scale-free graph of neurons** and **Hebbian synaptic learning**.

Key breakthroughs over Transformers:

| Property | Transformer | BDH |
|---|---|---|
| Activation | ~100% neurons fire | ~5% neurons fire |
| Memory | KV-cache grows with context | Constant Hebbian state |
| Attention | O(T²) complexity | O(T) linear |
| Interpretability | Black box | Graph directly visualizable |
| Learning | Frozen at inference | Continuous Hebbian updates |
| Max Context (T4 GPU) | ~12k tokens | 50k+ tokens |

---

## ✨ Features

### 1. ⚡ Sparsity Visualizer
- Feed tokens into both architectures side by side
- Watch BDH fire only ~5% of 200 neurons vs Transformer's ~97%
- Auto-demo mode with token-by-token animation

### 2. 📐 Memory Growth Chart
- Animated simulation of KV-cache growth vs BDH's flat Hebbian state
- Visual OOM crash marker at ~12k tokens for Transformers
- Live memory usage bars

### 3. 🧠 Hebbian Learning Animation
- Real-time 20×20 synaptic weight matrix (σ)
- Watch connections strengthen as tokens are processed
- Mean synaptic strength chart over time
- No backpropagation — inference-time learning

### 4. 🕸️ Scale-Free Graph Explorer
- Physics-based force-directed graph
- Hub neurons emerge naturally (power-law degree distribution)
- Hover to highlight connections
- Add neurons dynamically

### 5. 🔬 Monosemantic Synapse Probe
- Click concept categories: Currency, Countries, Numbers, Names, Animals, Science
- BDH shows clean dedicated synapse clusters
- Transformer shows noisy, uninterpretable activation
- Side-by-side comparison

---

## 🚀 Getting Started

### Run Locally
```bash
# Just open the HTML file in any browser — no dependencies!
open bdh_visualizer.html
```

### Deploy to HuggingFace Spaces
1. Create a new Space → Static HTML
2. Upload `bdh_visualizer.html` as `index.html`
3. Your demo is live instantly

---

## 🏗️ Tech Stack

- **Pure HTML / CSS / JavaScript** — zero dependencies
- **Canvas API** — for all charts and graph rendering
- **CSS animations** — micro-interactions and transitions
- **Google Fonts** — Syne + Space Mono

---

## 📖 Architecture Reference

BDH is based on the paper:

> *Dragon Hatchling: A Biologically-Inspired Post-Transformer Architecture*
> Pathway Research · [arxiv:2509.26507](https://arxiv.org/abs/2509.26507)
> 🏆 #2 Most Downloaded Paper on HuggingFace (2025)

### Core Equations

**Hebbian Update Rule:**
```
σ_new = σ_old + η · (x_pre ⊗ x_post)
```

**Graph Topology:**
```
G_x = E @ D_x
```
Where E is the edge matrix and D_x is the sparse diagonal activation matrix.

---

## 📁 Project Structure

```
bdh-explorer/
├── index.html          # Complete single-file app
└── README.md           # This file
```

---

## 🎯 Hackathon Submission

- **Track:** Path A — Visualization
- **Goal:** Make BDH architecture understandable to non-experts
- **Evaluation Criteria:** Visual clarity, interactivity, educational value

---

## 👤 Author

Built with ❤️ for the BDH Hackathon.

---

## 📄 License

MIT License — free to use, modify, and distribute.
