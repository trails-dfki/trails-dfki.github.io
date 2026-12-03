---
title: When Tokenization is Secretly Output Supervision
authors:
- Tanja Baeumel
- Josef Van Genabith
- Simon Ostermann
date: '2026-10-01'
publishDate: '2026-12-03T11:06:50Z'
publication_types:
- paper-conference
publication: Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing
publication_short: EMNLP 2026
abstract: 'Tokenization in language models is treated by default as an input preprocessing decision. We argue that this framing is incomplete: in autoregressive models, tokenizer granularity determines what the model must resolve in a single forward pass, and therefore the supervision signal it receives. This affects both the difficulty of the learning problem and the representations that emerge inside the model. We test this in a controlled experiment on numeric reasoning with a novel decoupling of input and output tokenization. As the output supervision view predicts, differences in task performance, training dynamics, and model internals are induced by output tokenization and largely invariant to input tokenization. This may matter in practice, because models with different tokenization strategies differ not only in input representation but in the task they were trained on. Comparisons between models may thus partly reflect task definition rather than ability. A survey of 120 recent *CL papers on numeric reasoning confirms that this is rarely acknowledged: only about 10% report the numeric tokenization of the models they evaluate, while 69% compare across tokenization, and thus supervision, regimes without reporting it. While prior work documents that tokenization consistently affects model performance, there is no principled account of why. We argue that framing tokenization as output supervision provides that account.'
summary: ''
tags: []
featured: false
doi: 10.18653/2026.emnlp-main.2452
url_pdf: https://aclanthology.org/2026.emnlp-main.2452.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2026.emnlp-main.2452/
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
  tldr: This position paper argues that in autoregressive models the tokenizer defines what the model must predict in one forward pass, so it is an output supervision signal and not just input preprocessing. Experiments on arithmetic that decouple input from output tokenization show that performance, training dynamics and internal representations depend on the output tokenization, and a survey finds that only about 10% of 120 papers on numeric reasoning report it.
  tldr_source: manual
---
