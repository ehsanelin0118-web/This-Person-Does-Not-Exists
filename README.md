## 🧠 My Own Trained Model

**Model Size:** ~7.55M parameters (v3.0)
**Architecture:** Custom GAN — Generator + Discriminator
**Training:** Trained from scratch
**Pretrained Models:** None

### ⚔️ My Model vs Real Models

| Model                | Parameters | Type       |
| -------------------- | ---------: | ---------- |
| **My GAN v3.0**      | **~7.55M** | Custom GAN |
| **My GAN v3.9-HIGH** | **>9.58M** | Custom GAN |
| StyleGAN2            |       ~60M | GAN        |
| BigGAN               |      100M+ | GAN        |

### 📦 About the Dataset

**Dataset:** CelebA Full
**Size:** ~1.39 GB
**Resolution:** 128×128 RGB
**Purpose:** Human face generation

### 🏗️ Model Creation

Built completely from scratch using **PyTorch**.

The model was developed through multiple versions, with changes to the Generator and Discriminator architecture, normalization, residual connections, noise injection, self-attention, spectral normalization, and upsampling methods.

### 🧠 GAN Project

This project was created as a practical GAN development experiment — from dataset preparation and architecture design to training, debugging, and iterative model development.

**Goal:** Build, train, and understand a custom image-generation model without relying on pretrained GAN models.
