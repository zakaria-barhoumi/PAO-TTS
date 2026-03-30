# 🚗 AutoVoice : Système TTS Temps Réel pour l'Embarqué Automobile
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat&logo=PyTorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-Optimized-success)
![Status](https://img.shields.io/badge/Status-State_of_the_Art-gold)

> **L'objectif :** Créer l'assistant vocal le plus réactif et naturel possible pour un environnement de conduite, en surmontant les limites matérielles (CPU limité) grâce à une architecture non-autorégressive optimisée.

## 🧠 À propos du projet

Dans le contexte d'un véhicule, la latence n'est pas qu'une question de confort, c'est une question de sécurité. Les architectures traditionnelles (comme Tacotron 2) génèrent la voix mot par mot, ce qui est beaucoup trop lent. 

**AutoVoice** résout ce problème en combinant la génération parallèle de **FastSpeech 2** avec la synthèse haute-fidélité et ultra-rapide de **HiFi-GAN**.

### ⚡ Le Pipeline TTS

1. **Texte brut** ➔ Normalisation & G2P (Grapheme-to-Phoneme)
2. **Phonèmes** ➔ 🚀 `FastSpeech 2` (Prédiction de la durée, du pitch et de l'énergie)
3. **Mel-Spectrogramme** ➔ 🔊 `HiFi-GAN` (Vocoder)
4. **Signal Audio** ➔ Haut-parleurs du véhicule (< 1 RTF)

---

## 🔬 Pourquoi ce choix technologique ?

<details>
<summary><b>1. Pourquoi FastSpeech 2 et non VITS ou Tacotron 2 ? (Cliquez pour lire)</b></summary>
<br>
Bien que <b>VITS</b> offre une qualité vocale exceptionnelle (end-to-end), il est très lourd en mémoire et complexe à optimiser pour un CPU automobile. <b>Tacotron 2</b> est autorégressif, ce qui entraîne une latence insupportable. <b>FastSpeech 2</b> génère les spectrogrammes en parallèle, offrant une latence minimale tout en permettant un contrôle précis de la voix (vitesse, intonation) grâce à ses adaptateurs de variance.
</details>

<details>
<summary><b>2. Pourquoi HiFi-GAN comme vocoder ? (Cliquez pour lire)</b></summary>
<br>
Le vocoder est le goulot d'étranglement classique du TTS. <b>WaveNet</b> est trop lent. <b>WaveGlow</b> est trop gourmand en ressources GPU. <b>HiFi-GAN</b> offre le meilleur compromis actuel : il est capable de générer de l'audio beaucoup plus vite que le temps réel tout en conservant une excellente fidélité acoustique.
</details>

---

## 📂 Structure de l'Architecture

<details>
<summary><b>Voir l'arborescence du projet</b></summary>

```text
autovoice/
├── configs/                 # Fichiers YAML (hyperparamètres)
├── data/                    # Données brutes et prétraitées (non trackées)
├── models/                  # Cœur du réseau de neurones
│   ├── fastspeech2.py       # Modèle acoustique
│   └── hifigan.py           # Vocoder
├── utils/                   # Traitement audio et texte
├── export/                  # Modèles convertis en ONNX pour la voiture
├── preprocess.py            # Extraction des Mel-spectrogrammes
├── train.py                 # Boucle d'entraînement
└── synthesize.py            # Script d'inférence pour la voiture
