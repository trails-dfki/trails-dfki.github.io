---
title: Cross-Prompt Encoder for Low-Performing Languages
authors:
- Beso Mikaberidze
- Temo Saghinadze
- Simon Ostermann
- Philipp Müller
date: '2025-12-01'
publishDate: '2026-12-03T11:08:04Z'
publication_types:
- paper-conference
publication: Proceedings of the 14th International Joint Conference on Natural Language Processing and the 4th Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics
publication_short: Findings of IJCNLP 2025
abstract: 'Soft prompts have emerged as a powerful alternative to adapters in parameter-efficient fine-tuning (PEFT), enabling large language models (LLMs) to adapt to downstream tasks without architectural changes or parameter updates. While prior work has focused on stabilizing training via parameter interaction in small neural prompt encoders, their broader potential for transfer across languages remains unexplored. In this paper, we demonstrate that a prompt encoder can play a central role in improving performance on low-performing languages—those that achieve poor accuracy even under full-model fine-tuning. We investigate a lightweight encoder paired with multi-source training on typologically diverse languages. We call this architecture-training combination the Cross-Prompt Encoder (XPE), and show that it advances the capture of abstract, transferable patterns across languages. To complement XPE, we propose a Dual Soft Prompt mechanism that combines an encoder-based prompt with a directly trained standard soft prompt. This hybrid design proves especially effective for target languages that benefit from both broadly shared structure and language-specific alignment. Text classification experiments with a transformer encoder (XLM-R) on the SIB-200 benchmark reveal a consistent trade-off: XPE is most effective for low-performing languages, while hybrid variants offer broader adaptability across multilingual settings.'
summary: ''
tags: []
featured: false
doi: 10.18653/v1/2025.findings-ijcnlp.144
url_pdf: https://aclanthology.org/2025.findings-ijcnlp.144.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.findings-ijcnlp.144/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: ijcnlp-2025
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: The Cross-Prompt Encoder (XPE) trains a lightweight soft-prompt encoder on several typologically diverse source languages to capture patterns that transfer to languages which do poorly even with full fine-tuning. On SIB-200 with XLM-R, XPE works best for these low-performing languages, while a dual variant that adds a standard soft prompt adapts better across other multilingual settings.
  tldr_source: manual
---
