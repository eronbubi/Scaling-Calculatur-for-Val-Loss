<div align="center">

# 📉 Scaling Calculator for Val Loss

### by [Convergent](https://github.com/eronbubi)

**Enter parameters and tokens for two models. Get the estimated validation loss, the winner, and whether each model is under-, over- or perfectly trained.**

![Made with HTML](https://img.shields.io/badge/made%20with-HTML%20%2B%20JS-e34f26?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/dependencies-0-16a34a?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-2f5bff?style=for-the-badge)
![Based on](https://img.shields.io/badge/based%20on-Chinchilla-8b5cf6?style=for-the-badge)

</div>

---

## ✨ What it does

| | |
|---|---|
| 🧮 **Val loss estimate** | Predicts the validation loss of a model from its size and training tokens |
| 🏆 **Winner** | Shows which of the two models ends up better and by how much |
| 🎯 **Training status** | Tells you if a model is **under-trained**, **perfectly trained** or **over-trained** |
| 🔀 **Three modes** | Compare two models, check a single one, or plan from a budget |
| 🧭 **Budget planner** | Give GPU hours, FLOPs, a model size or a token count and get the best matching model |
| 🔁 **Epochs** | Repeated data is converted to effective tokens (Muennighoff et al.) |
| ⏱️ **Time and cost** | GPU hours and money from your TFLOPs, MFU and price, with presets for common GPUs |
| 🧱 **Architecture helper** | Layers, width and vocab size to parameter count, one click to apply |
| 📈 **Two charts** | Loss over tokens, and IsoFLOP curves with the optimum marked |
| 🔮 **Forecast** | Best model and loss at ×2, ×4, ×10 and ×100 compute |
| 🌡️ **Perplexity** | Shown next to every loss |
| 🧮 **Lifetime compute** | Optional inference tokens add serving cost to the total |
| 🖼️ **Image export** | Download the result as a shareable `.png` card |
| 💾 **File export** | `.json`, `.csv`, `.md`, or copy the JSON or a ready-to-post text |
| 🕘 **History** | Save comparisons and restore them with one click, inputs persist between visits |
| 🌍 **DE / EN** | Switch the whole UI between German and English |
| 🎛️ **Presets** | 800M vs. 400M, Chinchilla vs. Gopher, Llama 3 8B, 30M × 1B |
| 🔢 **Flexible units** | Pick `K`, `M`, `B` or `T` for every input, no manual conversion |
| ⚡ **Live** | Results update while you type |
| 📦 **Zero dependencies** | One `index.html`. Open it and go |

## 🧠 How it works

The loss comes from the parametric Chinchilla scaling law (Hoffmann et al., 2022), using the corrected constants from the replication by Besiroglu et al. (2024):

```
L(N, D) = E + A / N^α + B / D^β
```

| Symbol | Meaning | Value |
|---|---|---|
| `N` | number of parameters | your input |
| `D` | number of training tokens | your input |
| `E` | irreducible loss | 1.8172 |
| `A` | parameter term | 482.01 |
| `B` | data term | 2085.43 |
| `α` | parameter exponent | 0.3478 |
| `β` | data exponent | 0.3658 |

Training compute is approximated with `C ≈ 6 · N · D`.

### 🎯 Training status

The compute-optimal ratio of tokens per parameter is **not fixed**. It depends on the model's compute budget, so the calculator minimises the loss for the same `6·N·D` and compares your ratio to that optimum. Roughly, it lands between 18 and 29 tokens per parameter for models from 10M to 70B parameters.

| Your ratio vs. optimum | Status |
|---|---|
| below 70 % | 🥀 Under-trained |
| 70 % to 130 % | 😎 Perfectly trained |
| above 130 % | 💀 Over-trained |

## 🧪 Example

Same compute (`6·N·D ≈ 1.6e19` FLOPs), two very different models:

| | Model A | Model B |
|---|---|---|
| Parameters | 800M | 400M |
| Tokens | 3.4B | 6.8B |
| Tokens / Param | 4.25 | 17 |
| Optimum for its compute | ≈ 24 | ≈ 24 |
| Estimated val loss | **2.883** | **2.836** |
| Status | Under-trained | Perfectly trained |

➡️ **Model B wins**, even though it is half the size. It is also half as expensive at inference.

## 🚀 Usage

```bash
git clone https://github.com/eronbubi/Scaling-Calculatur-for-Val-Loss
cd Scaling-Calculatur-for-Val-Loss
open index.html   # or just double-click it
```

To host it for free, enable **GitHub Pages** under *Settings → Pages* and pick the `main` branch.

## ⚠️ Limits

- The constants are fitted on **web text** with roughly **one epoch**. For code, chess data or multiple epochs the real loss will differ.
- The result is an **estimate**, not a measured value. Use it to compare setups, not to predict exact numbers.
- The fit was made for larger models. For very small models (a few million parameters) treat it as a rough guide.

## 🛠️ Tweak it

All constants live at the top of the script in `index.html`:

```js
const K = {E:1.8172, A:482.01, B:2085.43, a:0.3478, b:0.3658};
```

Fitted your own scaling law? Drop in your values and the whole page follows, including the optimal tokens per parameter.

## 📄 License

MIT, see [LICENSE](LICENSE).

<div align="center">

Built with ❤️ by **Convergent**

</div>
