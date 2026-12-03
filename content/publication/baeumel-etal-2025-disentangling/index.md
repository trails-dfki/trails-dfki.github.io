---
title: 'Disentangling Mathematical Reasoning in LLMs: A Methodological Investigation of Internal Mechanisms'
authors:
- Tanja Baeumel
- Josef van Genabith
- Simon Ostermann
date: '2025-11-01'
publishDate: '2026-12-03T11:06:55Z'
publication_types:
- paper-conference
publication: Proceedings of The 3rd Workshop on Mathematical Natural Language Processing (MathNLP 2025)
publication_short: MathNLP 2025
abstract: Large language models (LLMs) have demonstrated impressive capabilities, yet their internal mechanisms for handling reasoning-intensive tasks remain underexplored. To advance the understanding of model-internal processing mechanisms, we present an investigation of how LLMs perform arithmetic operations by examining internal mechanisms during task execution. Using early decoding, we trace how next token predictions are constructed across layers. Our experiments reveal that while the models recognize arithmetic tasks early, correct result generation occurs only in the final layers. Notably, models proficient in arithmetic exhibit a clear division of labor between attention and MLP modules, where attention propagates input information and MLP modules aggregate it. This division is absent in less proficient models. Furthermore, successful models appear to process more challenging arithmetic tasks functionally, suggesting reasoning capabilities beyond factual recall.
summary: ''
tags: []
featured: false
doi: 10.18653/v1/2025.mathnlp-main.16
url_pdf: https://aclanthology.org/2025.mathnlp-main.16.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.mathnlp-main.16/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: mathnlp-2025
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: Early decoding of the residual stream shows that LLMs recognize an arithmetic task in early layers but only produce the correct result in the final layers. In models that are good at arithmetic, attention propagates the operands and MLPs aggregate them, a division of labour that is missing in weaker models, and harder problems seem to be solved function-like rather than by recall.
  tldr_source: manual
---
