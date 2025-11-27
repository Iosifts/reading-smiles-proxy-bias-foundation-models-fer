# Reading Smiles: Proxy Bias in Foundation Models for Facial Emotion Recognition

This repository accompanies the paper:

> **Reading Smiles: Proxy Bias in Foundation Models for Facial Emotion Recognition**  
> Iosif Tsangko, Andreas Triantafyllopoulos, Adem Abdelmoula, Adria Mallol-Ragolta, Björn W. Schuller  

- 📄 **Publisher version (open access, IEEE Access)**: https://doi.org/10.1109/ACCESS.2025.3636968  
- 📄 **Preprint (arXiv)**: https://arxiv.org/abs/2506.19079  

---

## Overview

Foundation Models (FMs), and in particular **Vision–Language Models (VLMs)** such as GPT-4o, are increasingly used for **facial emotion recognition** and broader **affective computing** tasks. Despite impressive **zero-shot** performance, their decisions can hinge on **proxy bias** – spurious visual cues that act as shortcuts rather than psychologically grounded signals of affect (for example, simply “seeing teeth” and inferring “happiness”).

In this work we:

1. **Benchmark 10 VLMs** of varying scale on a **teeth-annotated subset of the AffectNet dataset** to quantify the impact of visible teeth on emotion recognition.
2. Demonstrate **consistent drops in performance when teeth are not visible**, indicating a strong shortcut dependency on this proxy cue.
3. Propose a **structured introspection protocol** for GPT-4o that forces the model to report intermediate **facial attributes** (e.g., eyebrow position, mouth openness, eye shape) before predicting affect.
4. Show via **regression analysis** that these intermediate attributes explain **>70% of GPT-4o’s continuous valence–arousal outputs**, revealing an internally consistent yet shortcut-driven mapping from perception to affect.
5. Discuss implications for **bias, fairness, and safety** in high-stakes use cases such as **mental-health monitoring, educational feedback, and human–AI interaction.**

This repository collects **configs, scripts, and documentation** to help researchers reproduce or extend our analysis of **proxy bias in foundation models for facial emotion recognition**.

---

## Paper

- **Title:** Reading Smiles: Proxy Bias in Foundation Models for Facial Emotion Recognition  
- **Authors:** Iosif Tsangko, Andreas Triantafyllopoulos, Adem Abdelmoula, Adria Mallol-Ragolta, Björn W. Schuller  
- **Venue:** IEEE Access (Early Access), 2025  
- **DOI:** 10.1109/ACCESS.2025.3636968  

### Recommended citation

I. Tsangko, A. Triantafyllopoulos, A. Mallol-Ragolta and B. W. Schuller, "Reading Smiles: Proxy Bias in Foundation Models for Facial Emotion Recognition," in IEEE Access, doi: 10.1109/ACCESS.2025.3636968.
keywords: {Teeth;Emotion recognition;Frequency modulation;Benchmark testing;Annotations;Visualization;Foundation models;Artificial intelligence;Facial features;Computational modeling;Affective Computing;Emotion Recognition;Vision-Language Models;Teeth Visibility;Foundation Models;Explainability;Bias in AI},

