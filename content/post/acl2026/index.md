---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Four papers by TRAILS authors accepted to ACL 2026 and co-located workshops"
subtitle: ""
summary: ""
authors: []
tags: []
categories: []
date: 2026-01-25T09:24:01+02:00
lastmod: 2026-12-03
featured: false
draft: false

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: []
---


Four papers from researchers in the TRAILS project have been accepted to the [64th Annual Meeting of the Association for Computational Linguistics (ACL 2026)](https://2026.aclweb.org/) and co-located workshops: one in the Main conference, one in Findings, one at [SemEval-2026](https://semeval.github.io/SemEval2026/) and one at the [6th Workshop on Trustworthy NLP (TrustNLP 2026)](https://trustnlpworkshop.github.io/). All four are about activation steering: changing a model's behaviour at inference time by intervening on its internal representations instead of its weights or prompt.

"From Weights to Activations: Is Steering the Next Frontier of Adaptation?" by Ostermann et al. (Main conference) argues that steering should be treated as a form of model adaptation in its own right. The paper defines functional criteria for adaptation methods and uses them to compare steering with fine-tuning, parameter-efficient methods and prompting, positioning it as a paradigm for local and reversible behaviour change without parameter updates.

To compare steering methods for language control, "CLaS-Bench: A Cross-Lingual Alignment and Steering Benchmark" by Gurgurov et al. (Findings) offers a parallel-question benchmark covering 32 languages that scores both whether the model answers in the target language and whether the answer stays relevant. Across languages, the simple residual-stream DiffMean method beats more elaborate approaches such as probe directions, language-specific neurons and sparse autoencoders, and language-specific structure emerges mainly in later layers.

Sparse autoencoders get a second chance in "Multilingual steering by design: Multilingual sparse autoencoders and principled layer selection" by Al Ghussin et al. (TrustNLP): training them on multilingual instead of English-only data makes language control more reliable, and a rule based on cross-lingual alignment and language separability predicts the right layer to steer without searching all layers. At SemEval, "DFKI-MLT at SemEval-2026 Task 7: Steering multilingual models towards cultural knowledge" by Al Ghussin et al. applies language steering vectors to questions about cultural knowledge, reaching 86.96% accuracy and 7th place out of 17 teams in the multiple-choice track, and finds that the gains depend strongly on the layer, the language-region pair and the prompt.

{{< cite page="/publication/gurgurov-etal-2025-clas" view="4" >}}
{{< cite page="/publication/ostermann-etal-2026-from" view="4" >}}
{{< cite page="/publication/ghussin-etal-2026-steering" view="4" >}}
{{< cite page="/publication/ghussin-etal-2026-multilingual" view="4" >}}
