---
title: 'FineWeb-CLaR: Culture, Language, and Region Annotations for Benchmark-Aligned Corpus Auditing'
authors:
- Yusser Al Ghussin
- Eva Gavaller
- Cristina España-Bonet
- Josef Van Genabith
- Simon Ostermann
date: '2026-10-01'
publishDate: '2026-12-03T11:04:57Z'
publication_types:
- paper-conference
publication: Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing
publication_short: EMNLP 2026
abstract: Cultural evaluation coverage and robustness in language models are difficult to diagnose because pretraining corpora and cultural benchmarks are rarely indexed with comparable metadata. Benchmarks increasingly target culturally situated phenomena at the level of languages, regions, and locale-specific practices, while web-scale corpora are usually organized only by language. A shared culture–language–region layer makes these resources comparable, enabling audits of whether a target cultural phenomenon is represented in pretraining data, evaluated by benchmarks or both. To this end, we introduce FineWeb-CLaR, a large-scale annotated dataset derived from FineWeb and FineWeb-2 that places web documents on a shared culture–language–region axis for corpus auditing and benchmark alignment. FineWeb-CLaR annotates the full 30.9B-document collection from FineWeb and FineWeb-2 with URL-derived region labels and cultural-topic provenance. Our region resolver assigns a non-empty region to 25.61% of documents (7.92B). For cultural-topic analysis, we induce locale-specific topics and project them onto the 14 leaves of the Cultural Taxonomy of Liu et al. (2025), producing Locale Topic Distributions (LTDs) for corpus-side comparison. We also annotate 277 cultural NLP benchmarks with the same taxonomy, language coverage, and region coverage. Together, these resources enable direct comparison between corpus-side pretraining evidence and benchmark-side evaluation coverage.
summary: ''
tags: []
featured: false
doi: 10.18653/2026.emnlp-main.2216
url_pdf: https://aclanthology.org/2026.emnlp-main.2216.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.emnlp-main.2216/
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
  tldr: FineWeb-CLaR annotates all 30.9B documents of FineWeb and FineWeb-2 with URL-derived region labels and cultural topics mapped onto a shared cultural taxonomy, and annotates 277 cultural NLP benchmarks the same way. This makes it possible to check whether a cultural phenomenon is actually present in pretraining data, covered by benchmarks, or both.
  tldr_source: manual
---
