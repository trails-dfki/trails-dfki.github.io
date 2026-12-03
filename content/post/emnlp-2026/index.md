---
title: "Eight papers by TRAILS authors accepted to EMNLP 2026 and co-located workshops"
subtitle: ''
summary: ''
authors: []
tags: []
categories: []
date: '2026-10-01'
lastmod: 2026-12-03
featured: false
draft: false
image:
  caption: ''
  focal_point: ''
  preview_only: false
projects:
- TRAILS
pubsync_venue: emnlp-2026
---


Eight papers from researchers in the TRAILS project have been accepted to the [2026 Conference on Empirical Methods in Natural Language Processing (EMNLP 2026)](https://2026.emnlp.org/) and its co-located workshops, which take place October 24–29, 2026: four in the Main conference, one in Findings, two at the [BlackboxNLP workshop](https://blackboxnlp.github.io/2026/) and one at the Workshop on Document Intelligence and Understanding.

Several of the papers look inside multilingual LLMs. "Separating Syntax from Language: A Mechanistic Account of Translation in Multilingual LLMs" by Sonkin et al. (Findings) shows with activation patching that models fix the target word order before the output language, and the output language before the concept, and finds attention heads that react to syntactic reordering while staying largely blind to language identity. "The Latin Substrate: How Language Models Represent and Mediate Script Choice" by Gurgurov et al. (BlackboxNLP) finds that a single linear direction can flip a model's output script and that a few late-layer attention heads gate script choice; non-Latin output comes from a compact gate, while Latin output emerges diffusely, as if Latin were the model's default. In "Tracing Stereotypes from Representation to Output in Multilingual LLMs", Tumurchuluun et al. compare probing, attribution patching and sparse autoencoder features in three LLMs: stereotype information is most decodable 36–53% of the model's depth before it actually shapes the output, and only 6–18% of the stereotype features act the same across languages.

Steering vectors are the tool of choice in two papers. "Want Better Synthetic Data? Steer It: Activation Steering for Low-Resource Language Generation" by Cegin et al. replaces few-shot prompting with steering towards a language's identity or towards well-formed text when generating training data; across four LLMs and 11 languages, steering in early layers makes the data more diverse and often trains better classifiers. "Compositional Multilingual and Behavioral Attribute Steering" by Kang et al. (BlackboxNLP) shows that steering vectors for output language, jailbreaking and conciseness can simply be added up without training, as long as each is injected at its own best layer and strength; the vectors turn out to be nearly orthogonal.

"When Tokenization is Secretly Output Supervision" by Baeumel et al. argues that the tokenizer defines what an autoregressive model must predict in one forward pass, making it a supervision signal rather than mere preprocessing. Arithmetic experiments that decouple input from output tokenization support this, and a survey finds that only about 10% of 120 papers on numeric reasoning report the tokenization of the models they compare.

On the data side, "FineWeb-CLaR: Culture, Language, and Region Annotations for Benchmark-Aligned Corpus Auditing" by Al Ghussin et al. annotates all 30.9B documents of FineWeb and FineWeb-2 with region labels and cultural topics, and 277 cultural NLP benchmarks with the same taxonomy, so one can check whether a cultural phenomenon is present in pretraining data, covered by benchmarks, or both. Finally, "Ontology-Guided Procedural Knowledge Extraction and Validation Case Study on the Lockout-Tagout Documents" by Oguz et al. builds procedural knowledge graphs from the text and diagrams of safety-critical Lockout-Tagout documents with LLMs and VLMs, and shows that ontology-based checks are needed to catch safety-critical errors that embedding-based similarity misses.

{{< cite page="/publication/ghussin-etal-2026-fineweb" view="4" >}}
{{< cite page="/publication/sonkin-etal-2026-separating" view="4" >}}
{{< cite page="/publication/cegin-etal-2026-want" view="4" >}}
{{< cite page="/publication/gurgurov-etal-2026-latin" view="4" >}}
{{< cite page="/publication/kang-etal-2026-compositional" view="4" >}}
{{< cite page="/publication/oguz-etal-2026-ontology" view="4" >}}
{{< cite page="/publication/tumurchuluun-etal-2026-tracing" view="4" >}}
{{< cite page="/publication/baeumel-etal-2026-tokenization" view="4" >}}
