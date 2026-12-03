---
title: 'SONAR-SLT: Multilingual Sign Language Translation via Language-Agnostic Sentence Embedding Supervision'
authors:
- Yasser Hamidullah
- Shakib Yazdani
- Cennet Oguz
- Josef van Genabith
- Cristina España-Bonet
date: '2025-11-01'
publishDate: '2026-12-03T11:05:10Z'
publication_types:
- paper-conference
publication: Proceedings of the Tenth Conference on Machine Translation
publication_short: WMT 2025
abstract: Sign language translation (SLT) is typically trained with text in a single spoken language, which limits scalability and cross-language generalization. Earlier approaches have replaced gloss supervision with text-based sentence embeddings, but up to now, these remain tied to a specific language and modality. In contrast, here we employ language-agnostic, multimodal embeddings trained on text and speech from multiple languages to supervise SLT, enabling direct multilingual translation. To address data scarcity, we propose a coupled augmentation method that combines multilingual target augmentations (i.e. translations into many languages) with video-level perturbations, improving model robustness. Experiments show consistent BLEURT gains over text-only sentence embedding supervision, with larger improvements in low-resource settings. Our results demonstrate that language-agnostic embedding supervision, combined with coupled augmentation, provides a scalable and semantically robust alternative to traditional SLT training.
summary: ''
tags: []
featured: false
doi: 10.18653/v1/2025.wmt-1.18
url_pdf: https://aclanthology.org/2025.wmt-1.18.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.wmt-1.18/
- name: arXiv
  url: https://arxiv.org/abs/2510.19398
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: wmt-2025
  sources:
  - acl
  added: '2026-12-03'
  tldr: SONAR-SLT supervises sign language translation with language-agnostic, multimodal SONAR sentence embeddings instead of text in a single spoken language, so one model can translate sign language videos directly into many languages. Combined with an augmentation that pairs multilingual target translations with video perturbations, it gives consistent BLEURT gains over text-only embedding supervision, especially in low-resource settings.
  tldr_source: manual
---
