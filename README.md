# Generative Models · Practice Notebooks

**Astana IT University · Academic year 2026–2027, Trimester 2**
Lecturer: Ruslan Khamedov

This repository holds the practice notebooks for the *Generative Models* course. Every notebook runs in **Google Colab** in your browser, so you don't need to install anything. Slides, project guidelines and announcements are on **Moodle**.

## How to use a notebook

1. Click the **Open in Colab** button next to the week.
2. In Colab, choose **File → Save a copy in Drive**. Always work in **your own copy**: changes made in the shared original are not saved.
3. Optional: **Runtime → Change runtime type → GPU** (T4). The training-heavy weeks need it.
4. Run the cells from top to bottom with `Shift + Enter`.

**No free GPU in Colab?** Use [Kaggle Notebooks](https://www.kaggle.com/code): *Create → New Notebook → File → Import Notebook*, then paste the GitHub link of the notebook. Kaggle gives about 30 free GPU hours per week.

## Weekly practice

| Week | Topic | Notebook |
|---|---|---|
| 1 | Prerequisite review: answers to the knowledge check, ML/DL refresher, PyTorch training loop on MNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rusKham/generative-models-2026/blob/main/Practice/Week_01_Prerequisite_Review/Week01_Practice_Prerequisite_Review.ipynb) |
| 2 | Autoencoder and Variational Autoencoder (VAE) on MNIST / Fashion-MNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rusKham/generative-models-2026/blob/main/Practice/Week_02_Autoencoders_VAE/Week02_Practice_Autoencoders_VAE.ipynb) |
| 3 | DCGAN: training a GAN, mode collapse | coming soon |
| 4 | Conditional GAN; evaluating generative models with FID | coming soon |
| 5 | Denoising diffusion (DDPM) from scratch | coming soon |
| 6 | Text-to-image with Hugging Face `diffusers` | coming soon |
| 7 | A character-level GPT | coming soon |
| 8 | Large language models: decoding strategies and LoRA fine-tuning | coming soon |
| 9 | CLIP: zero-shot classification and CLIP score | coming soon |
| 10 | Project consultations | none |

New notebooks are added here each week. Refresh this page to see them.

## Tools we use

Python · PyTorch · Google Colab / Kaggle · Hugging Face (`transformers`, `diffusers`, `peft`) · GitHub (for your team project)

## Main textbook

Simon J. D. Prince, *Understanding Deep Learning*, MIT Press, 2023. Free online: <https://udlbook.github.io/udlbook/>
