---
title: Low-Resource Transliteration for Roman-Urdu and Urdu Using Transformer-Based Models
authors:
- Umer Butt
- Stalin Varanasi
- Günter Neumann
date: '2025-05-01'
publishDate: '2026-12-03T11:06:42Z'
publication_types:
- paper-conference
publication: Proceedings of the Eighth Workshop on Technologies for Machine Translation of Low-Resource Languages (LoResMT 2025)
publication_short: LoResMT 2025
abstract: As the Information Retrieval (IR) field increasingly recognizes the importance of inclusivity, addressing the needs of low-resource languages remains a significant challenge. Transliteration between Urdu and its Romanized form, Roman Urdu, remains underexplored despite the widespread use of both scripts in South Asia. Prior work using RNNs on the Roman-Urdu-Parl dataset showed promising results but suffered from poor domain adaptability and limited evaluation. We propose a transformer-based approach using the m2m100 multilingual translation model, enhanced with masked language modeling (MLM) pretraining and fine-tuning on both Roman-Urdu-Parl and the domain diverse Dakshina dataset. To address previous evaluation flaws, we introduce rigorous dataset splits and assess performance using BLEU, character-level BLEU, and CHRF. Our model achieves strong transliteration performance, with Char-BLEU scores of 96.37 for Urdu→Roman-Urdu and 97.44 for Roman-Urdu→Urdu. These results outperform both RNN baselines and GPT-4o Mini and demonstrate the effectiveness of multilingual transfer learning for low-resource transliteration tasks.
summary: ''
tags: []
featured: false
doi: 10.18653/v1/2025.loresmt-1.13
url_pdf: https://aclanthology.org/2025.loresmt-1.13.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.loresmt-1.13/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: loresmt-2025
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: Fine-tuning the multilingual m2m100 translation model with additional masked language model pretraining on Roman-Urdu-Parl and the more diverse Dakshina dataset gives Char-BLEU scores of 96.37 for Urdu→Roman-Urdu and 97.44 for the reverse direction. The model beats RNN baselines and GPT-4o Mini, and the paper fixes evaluation flaws in earlier work with stricter dataset splits.
  tldr_source: manual
---
