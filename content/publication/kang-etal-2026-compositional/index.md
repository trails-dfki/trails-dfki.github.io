---
title: Compositional Multilingual and Behavioral Attribute Steering
authors:
- Hyun Gu Kang
- Daniil Gurgurov
- Tanja Baeumel
- Josef Van Genabith
- Simon Ostermann
date: '2026-10-01'
publishDate: '2026-12-03T11:06:16Z'
publication_types:
- paper-conference
publication: 'Proceedings of the 9th BlackboxNLP Workshop: Analyzing and Interpreting Neural Networks for NLP'
publication_short: BlackboxNLP 2026
abstract: This study examines the compositionality of steering vectors for language and behavioral control in large language models. Focusing on language, jailbreak, and conciseness, we investigate whether additive, training-free composition of attribute steering vectors can preserve the intended steering effect of each attribute, across four instruction-tuned models from two model families and two size scales. We find that single-attribute steering is reliable for all three attributes, but only within an appropriate combination of intervention layer and steering strength, with abstract behaviors (jailbreak, conciseness) favoring middle layers and language favoring earlier layers. We show that additive composition of two attribute vectors succeeds in steering both attributes simultaneously when each is injected at its own best-performing layer, and that this partially extends to three simultaneously composed attributes, addressing an inconsistency left open by prior work on training-free composition. We further analyze the geometric properties of these steering vectors, finding that they are approximately orthogonal in the residual stream, consistent with their compositional behavior.
summary: ''
tags: []
featured: false
doi: 10.18653/2026.blackboxnlp-1.38
url_pdf: https://aclanthology.org/2026.blackboxnlp-1.38.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.blackboxnlp-1.38/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: blackboxnlp-2026
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: The paper asks whether steering vectors for output language, jailbreaking and conciseness can simply be added together without training. It works when each vector is injected at its own best layer and strength (language early, abstract behaviours in the middle), partly extends to three attributes at once, and the vectors turn out to be nearly orthogonal in the residual stream.
  tldr_source: manual
---
