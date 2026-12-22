---
title: 'Teaching LLMs to Speak Collaborative Filtering: Introducing VerbaLightGCN'
date: 2026-12-22
author: Khanh Ngo
featured: false
categories:
  - Publication
  - Presentation
  - Travel
tags: []
---
# Teaching LLMs to Speak Collaborative Filtering:

This July, I headed to Melbourne to attend the SIGIR 2026, which ran from 20 to 24 July. At there, I share my work, [Verbalizing LightGCN: Direct Learning of Textual Representations from User-Item Interaction Graph via LLMs](https://dl.acm.org/doi/10.1145/3805712.3809621), this is my first work in my PhD under supvervior from Prof. Hady W. Lauw.

For years, recommender systems have been caught between two worlds: collaborative filtering (CF) models that excel at finding hidden behavioral patterns but they they mainly exploit structural user-item interaction graphs while overlooking semantic signals from text and categories. Moreover, CF embeddings are abstract representations, which hampers interpretability and opportunities for explainable personalization. On the other hand, and Large Language Models (LLMs) that excel at understanding meaning and explaining why you might like something but they predictions rely mainly on content signals from item descriptions or user history, limiting the ability to capture high-order collaborative patterns.

![](/uploads/teaching-llms-to-speak-collaborative-filtering-introducing-verbalightgcn/img-7388.jpg)![](/uploads/teaching-llms-to-speak-collaborative-filtering-introducing-verbalightgcn/img-7388.heic)

*Professor Hady W. Lauw, my supervisor, and me at SIGIR 2026.*

In our paper, we ask a simple question: *Can LLM exploit the collaborative filtering itself ? Can we ran the entire graph-learning process natively in natural language?*

Motivated by this, we introduce VerbaLightGCN, a framework built on a CF-as-text paradigm. Instead of representing users and items as numerical embeddings, we represent them as evolving natural language profiles and replace every mathematical operation in LightGCN with Chain-of-Thought (CoT) reasoning steps. At a high level, VerbaLightGCN mirrors the classic graph neural network lifecycle entirely in text:

- Forward Pass (Textual Message Passing & Prediction): aggregate textual profiles across the user-item interaction graph. A user's profile is enriched by summarizing the profiles of items they've interacted with, and an item's profile is enriched by summarizing the types of users who engage with it. The LLM then reasons over these enriched profiles to predict which item the user prefers and naturally outputs a human-readable explanation alongside its prediction.
- Backward Pass (Textual Gradient Descent): Whenever the predictor makes a wrong prediction, a "Critic" LLM compares the prediction and its explanation against the ground truth, diagnoses the misconception, and updates the profile for user and item
- Profile Memory Management: To stop profiles from growing too long or drifting due to noisy clicks, a memory mechanism periodically merges recent updates into a single, concise summary that preserves long-term tastes.

What's Next? Because running LLM calls for graph aggregation and optimization introduces high inference costs and latency, VerbaLightGCN is best viewed as a conceptual first step toward a CF-as-text paradigm rather than a drop-in web-scale production ranker. Moving forward, we plan to explore more efficient, scalable architectures to make language-native collaborative filtering practical for real-world catalogs.

# Exploring Australia

It was wonderful to visit Australia right in the middle of winter. Alongside the conference, I had the chance to explore some of the beautiful places around Melbourne and Sydney.

My first stop was Mount Buller. Nestled in the Victorian Alps, Mount Buller is one of Australia's most popular winter destinations. It was my first time seeing snow and trying skiing, which made the experience even more special. Spending a day on the snow-covered slopes was truly unforgettable!

![](/uploads/teaching-llms-to-speak-collaborative-filtering-introducing-verbalightgcn/img-7415.jpg)

*My first skiing experience at Mount Buller*

Another highlight of my time in Melbourne was a trip along the Great Ocean Road. The coastal drive was packed with stunning scenery, from passing under the historic Memorial Arch and stopping at windswept lookouts to taking in the sheer scale of the limestone cliffs at Loch Ard Gorge. The highlight, of course, was the Twelve Apostles. These towering limestone stacks rise out of the crashing surf and look even more dramatic in person than in photos.

![](/uploads/teaching-llms-to-speak-collaborative-filtering-introducing-verbalightgcn/img-7534.jpg)

*Standing before the magnificent Twelve Apostles*

Before heading back to Singapore, I spent a few days in Sydney, which had a completely different vibe. I enjoyed walking along the waterfront at Circular Quay, Seeing the Sydney Opera House up close was a special moment, especially after having seen it so many times in pictures. I also took a walk along Bondi Beach and enjoyed the spectacular views of the deep blue ocean, golden sand and the coastal trail along the cliffs. It was the perfect way to close out an incredible Australian adventure.

![](/uploads/teaching-llms-to-speak-collaborative-filtering-introducing-verbalightgcn/img-8036.jpg)

*Ending my Australian trip at the iconic Sydney Opera House.*
