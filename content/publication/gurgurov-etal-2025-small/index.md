---
title: 'Small Models, Big Impact: Efficient Corpus and Graph-Based Adaptation of Small Multilingual Language Models for Low-Resource Languages'
authors:
- Daniil Gurgurov
- Ivan Vykopal
- Josef van Genabith
- Simon Ostermann
date: '2025-07-01'
publishDate: '2026-12-03T11:06:21Z'
publication_types:
- paper-conference
publication: 'Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 4: Student Research Workshop)'
publication_short: ACL 2025
abstract: 'Low-resource languages (LRLs) face significant challenges in natural language processing (NLP) due to limited data. While current state-of-the-art large language models (LLMs) still struggle with LRLs, smaller multilingual models (mLMs) such as mBERT and XLM-R offer greater promise due to a better fit of their capacity to low training data sizes. This study systematically investigates parameter-efficient adapter-based methods for adapting mLMs to LRLs, evaluating three architectures: Sequential Bottleneck, Invertible Bottleneck, and Low-Rank Adaptation. Using unstructured text from GlotCC and structured knowledge from ConceptNet, we show that small adaptation datasets (e.g., up to 1 GB of free-text or a few MB of knowledge graph data) yield gains in intrinsic (masked language modeling) and extrinsic tasks (topic classification, sentiment analysis, and named entity recognition). We find that Sequential Bottleneck adapters excel in language modeling, while Invertible Bottleneck adapters slightly outperform other methods on downstream tasks due to better embedding alignment and larger parameter counts. Adapter-based methods match or outperform full fine-tuning while using far fewer parameters, and smaller mLMs prove more effective for LRLs than massive LLMs like LLaMA-3, GPT-4, and DeepSeek-R1-based distilled models. While adaptation improves performance, pre-training data size remains the dominant factor, especially for languages with extensive pre-training coverage.The code for our experiments is available at https://github.com/d-gurgurov/Knowledge-Driven-Adaptation-LLMs.'
summary: ''
tags: []
featured: false
doi: 10.18653/v1/2025.acl-srw.24
url_pdf: https://aclanthology.org/2025.acl-srw.24.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.acl-srw.24/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: acl-2025
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: Adapting small multilingual models such as XLM-R with adapters on little data (up to 1 GB of GlotCC text or a few MB of ConceptNet knowledge graph data) improves low-resource languages on language modelling, topic classification, sentiment analysis and NER. The adapters match or beat full fine-tuning, and the small adapted models beat LLMs such as LLaMA-3 and GPT-4, though pre-training data size remains the dominant factor.
  tldr_source: manual
---
