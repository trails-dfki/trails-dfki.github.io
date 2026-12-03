---
title: 'TRepLiNa: Layer-wise CKA+REPINA Alignment Improves Low-Resource Machine Translation in Aya-23 8B'
authors:
- Toshiki Nakai
- Ravikiran Chikkala
- Lena Oberkircher
- Nicholas Jennings
- Natalia Skachkova
- Tatiana Anikina
- Jesujoba Oluwadara Alabi
date: '2025-12-01'
publishDate: '2026-12-03T11:08:12Z'
publication_types:
- paper-conference
publication: Proceedings of the 1st Workshop on Multimodal Models for Low-Resource Contexts and Social Impact (MMLoSo 2025)
publication_short: MMLoSo 2025
abstract: 'The 2025 Multimodal Models for Low-Resource Contexts and Social Impact (MMLoSo) Language Challenge addresses one of India’s most pressing linguistic gaps: the lack of resources for its diverse low-resource languages (LRLs). In this study, we investigate whether enforcing cross-lingual similarity in specific internal layers of a decoder-only multilingual large language model (LLM) can improve translation quality from LRL to high-resource language (HRL). Specifically, we combine Centered Kernel Alignment (CKA), a similarity metric that encourages representations of different languages to align, with REPINA, a regularization method that constrains parameter updates to remain close to the pretrained model, into a joint method we call TRepLiNa. In this research project, we experiment with zero-shot, few-shot, and fine-tuning settings using Aya-23 8B with QLoRA across MMLoSo shared task language pairs (Mundari, Santali, Bhili) with Hindi/English pivots. Our results show that aligning mid-level layers using TRepLiNa (CKA+REPINA) is a low-cost, practical approach to improving LRL translation, especially in data-scarce settings. Upon acceptance of the paper, we make our code public.'
summary: ''
tags: []
featured: false
doi: ''
url_pdf: https://aclanthology.org/2025.mmloso-1.3.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.mmloso-1.3/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: mmloso-2025
  sources:
  - acl
  added: '2026-12-03'
  tldr: TRepLiNa adds a loss that aligns the hidden representations of parallel sentences at one layer of Aya-23 8B (CKA), plus a regularizer that keeps high-resource representations stable (REPINA), to improve translation from Bhili, Mundari, Santali and Gondi into Hindi or English. Aligning mid layers, around layer 15, works best and is a cheap way to improve translation in data-scarce settings.
  tldr_source: manual
---
