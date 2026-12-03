---
title: 'Want Better Synthetic Data? Steer It: Activation Steering for Low-Resource Language Generation'
authors:
- Jan Cegin
- Daniil Gurgurov
- Yusser Al Ghussin
- Simon Ostermann
date: '2026-10-01'
publishDate: '2026-12-03T11:06:09Z'
publication_types:
- paper-conference
publication: Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing
publication_short: EMNLP 2026
abstract: 'Large language models (LLMs) have become an effective tool for synthetic data generation, including for low-resource languages, where generated data can improve downstream task performance. Current best-performing approaches typically rely on few-shot prompting with target-language examples, which increases inference costs and may reduce diversity through lexical anchoring. In this work, we investigate activation steering as an alternative for low-resource synthetic data generation. We study two steering strategies: Language Steering, which targets the linguistic identity of a language, and Quality Steering, which captures well-formedness by contrasting human-written and backtranslated text representations. We evaluate these methods across four open-source LLMs, multiple layers, and 11 typologically diverse languages by generating sentiment and topic classification data and fine-tuning smaller classifiers. Steering is applied in both zero-shot and few-shot prompting settings and compared against non-steered counterparts. Our results show that steering on early layers consistently improves the diversity of generated data while often yielding stronger downstream model performance, particularly for low-resource languages.'
summary: ''
tags: []
featured: false
doi: 10.18653/2026.emnlp-main.1290
url_pdf: https://aclanthology.org/2026.emnlp-main.1290.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.emnlp-main.1290/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: emnlp-2026
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: Instead of few-shot prompting with target-language examples, the paper steers LLM activations when generating synthetic classification data, either towards a language's identity or towards well-formed text (contrasting human-written with back-translated text). Across four LLMs and 11 languages, steering in early layers consistently makes the generated data more diverse and often trains better downstream classifiers, especially for low-resource languages.
  tldr_source: manual
---
