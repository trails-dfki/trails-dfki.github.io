---
title: 'Separating Syntax from Language: A Mechanistic Account of Translation in Multilingual LLMs'
authors:
- Mikhail Sonkin
- Tanja Baeumel
- Daniil Gurgurov
- Josef Van Genabith
- Simon Ostermann
date: '2026-10-01'
publishDate: '2026-12-03T11:06:01Z'
publication_types:
- paper-conference
publication: 'Findings of the Association for Computational Linguistics: EMNLP 2026'
publication_short: Findings of EMNLP 2026
abstract: Multilingual large language models (mLLMs) achieve strong performance in machine translation, yet our understanding of the mechanisms by which they transform representations from one language to another remains incomplete. Prior work suggests that translation decomposes into separable processes within an mLLM, where conceptual content is first represented independently, followed by a production into language-specific form. In this work, we show that translation is even more modular than previously assumed and that the output language production in translation processes is actually further separable into a syntax and a surface language process. We construct controlled multilingual datasets that isolate cross-linguistic differences in word order and use causal interventions and probing to track how representations are transformed during translation. We find that models first construct target-side word order before realizing the target language surface form. We identify individual attention heads that are selectively sensitive to syntactic transformations while remaining largely invariant to language identity. These results establish the commitment to a syntactic structure as an independent stage in translation, extending prior decompositions and showing how translation is implemented by functionally different components within mLLMs.
summary: ''
tags: []
featured: false
doi: 10.18653/2026.findings-emnlp.2115
url_pdf: https://aclanthology.org/2026.findings-emnlp.2115.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.findings-emnlp.2115/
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
  tldr: Using controlled word-order contrasts and activation patching, the paper shows that multilingual LLMs fix the target word order before they fix the output language, which in turn comes before the concept. It also finds individual attention heads that react to syntactic reordering while staying largely blind to language identity, making syntax a separate stage of translation.
  tldr_source: manual
---
