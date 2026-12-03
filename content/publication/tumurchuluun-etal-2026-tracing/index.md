---
title: Tracing Stereotypes from Representation to Output in Multilingual LLMs
authors:
- Ariun-Erdene Tumurchuluun
- Yusser Al Ghussin
- Pinzhen Chen
- Josef Van Genabith
- Koel Dutta Chowdhury
date: '2026-10-01'
publishDate: '2026-12-03T11:06:47Z'
publication_types:
- paper-conference
publication: Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing
publication_short: EMNLP 2026
abstract: Multilingual LLMs show stereotype-related behavior that varies across languages, but behavioral scores do not show where the relevant information is represented or how it affects the output. We compare linear probing, attribution patching, sparse autoencoders (SAEs) and feature ablation in Llama-3.1-8B, Qwen3-8B, and Gemma-2-9B. Probe performance peaks substantially earlier than attribution in all three models, with a separation of 36-53% of model depth. Retained Llama-Scope features often match the social category on which they were selected and form recurring semantic families, but their lexical alignment and ablation effects vary across SAE suites. Only 6-18% of evaluated residual-stream features have language-agnostic effects under our criterion, and none are category-agnostic. Language-agnostic features have larger mean ablation effects in Llama-Scope, but this pattern does not repeat in the other SAE suites. Decodability, output influence, and cross-lingual ablation effects therefore need to be measured separately.
summary: ''
tags: []
featured: false
doi: 10.18653/2026.emnlp-main.914
url_pdf: https://aclanthology.org/2026.emnlp-main.914.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.emnlp-main.914/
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
  tldr: Comparing probing, attribution patching and sparse autoencoder features in Llama-3.1, Qwen3 and Gemma-2, the paper finds that stereotype information is most decodable 36–53% of the model's depth earlier than where it actually shapes the output. Only 6–18% of the stereotype features have language-agnostic effects and none are category-agnostic, so decodability, output influence and cross-lingual effects need to be measured separately.
  tldr_source: manual
---
