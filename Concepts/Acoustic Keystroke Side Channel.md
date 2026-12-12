---
type: concept
aliases: []
tags:
  - concept
  - security
  - audio
---
# Acoustic Keystroke Side Channel

> [!note] General background
> This definition is general background. It is not taken from the project source.

An acoustic keystroke side channel leaks typed text through the sound of key presses. An attacker records the typing. Each key gives a slightly different sound. The attacker groups similar sounds and maps the groups to letters.

## Used in

- [[side-channel]]: tests this attack on one recording (`audio_3.wav`, 67.52 s, 304 true characters). The goal is to recover the text with no labeled training data and no LLM.
- [[side-channel]]: `audio.ipynb` detects 306 strokes, clusters them with K-means (27 clusters) and searches a letter mapping with English statistics.
- [[side-channel]]: `sidechannel.ipynb` follows a paper-style pipeline (UMAP, 29 agglomerative clusters, space-key detection by distance). Its detection cell fails, so the later stages have no saved output.
