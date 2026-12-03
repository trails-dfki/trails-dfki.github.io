---
title: 'The Latin Substrate: How Language Models Represent and Mediate Script Choice'
authors:
- Daniil Gurgurov
- Alan Saji
- Katharina Trinley
- Josef Van Genabith
- Simon Ostermann
date: '2026-10-01'
publishDate: '2026-12-03T11:06:13Z'
publication_types:
- paper-conference
publication: 'Proceedings of the 9th BlackboxNLP Workshop: Analyzing and Interpreting Neural Networks for NLP'
publication_short: BlackboxNLP 2026
abstract: 'Many languages are written in multiple scripts, requiring large language models (LLMs) to generate equivalent linguistic content in distinct orthographic forms. While prior work suggests that LLMs route information through shared latent representations, how they internally mediate script variation remains poorly understood. We study this question by first examining per-layer output distributions with the logit lens, which reveals consistent latent romanization during transliteration, and then through representational and mechanistic analyses of script generation. At the representational level, we show that scripts of the same language become increasingly separable across layers and that a simple linear steering direction can flip a model’s output script while largely preserving semantic content. The vectors generalizes asymmetrically to writing systems unseen during construction: it flips non-Latin output to Latin, but maps Latin output into varied non-Latin scripts. At the mechanistic level, we localize a small set of late-layer attention heads that causally mediate script choice. These heads transfer across unrelated languages and writing systems, suggesting that script routing is implemented by language-agnostic components. Across both analyses, we observe a consistent directional asymmetry: non-Latin output is produced by a compact, identifiable gate, while Latin-script output emerges from diffuse contributions across the model. Overall, our findings hint that LLMs organize script variation around shared latent representations while exhibiting a privileged substrate toward Latin script.'
summary: ''
tags: []
featured: false
doi: 10.18653/2026.blackboxnlp-1.49
url_pdf: https://aclanthology.org/2026.blackboxnlp-1.49.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.blackboxnlp-1.49/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: blackboxnlp-2026
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: 'LLMs romanize latently when transliterating, and a single linear steering direction can flip a model''s output script while keeping the content. A small set of late-layer attention heads gates script choice across unrelated languages, with a striking asymmetry: non-Latin output comes from a compact gate, while Latin output emerges diffusely, as if Latin were the model''s default substrate.'
  tldr_source: manual
---
