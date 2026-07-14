# CIFAR-10 Custom CNN + Explainable AI

A from-scratch **convolutional neural network** trained on **CIFAR-10**, paired with
three **explainability** techniques that reveal *what the network looks at* when it
classifies an image.

> MSc AI course project (Machine Learning & Deep Learning), University of Milano-Bicocca.
> Everything lives in a single, self-contained Colab notebook.

---

## 🧠 What's inside

- **Custom CNN** — a convolutional architecture built and trained from scratch on the
  10-class CIFAR-10 dataset (no pretrained backbone).
- **Grad-CAM** — class-activation heatmaps highlighting the image regions that drive
  each prediction.
- **Saliency maps** — pixel-level gradient attributions.
- **LIME** — model-agnostic local explanations over super-pixels.

Together these give complementary views — coarse (Grad-CAM), fine (saliency) and
perturbation-based (LIME) — of the same model's reasoning.

---

## 🚀 Run it

Open **`CIFAR10_CustomCNN_ExplainableAI.ipynb`** in
[Google Colab](https://colab.research.google.com/) (GPU runtime recommended) and run
all cells top to bottom. All dependencies (`torch`, `lime`, `matplotlib`, …) install
inside the notebook.

---

## 🛠 Tech stack

`Python` · `PyTorch` · `Grad-CAM` · `Saliency` · `LIME` · `matplotlib` · `Google Colab`
