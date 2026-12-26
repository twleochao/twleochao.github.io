---
layout: single
title: "UCI ARCALA Research Lab"
permalink: /projects/arcala/
classes: wide
---

**Role:** Research Assistant | **Stack:** PyTorch, HuggingFace Transformers (DistilBERT, BERT, RoBERTa), Next.js, Vercel AI SDK | **Time:** January 2025 - June 2026

Research at ARCALA Lab under Prof. Thomas Yeh, focused on LLM evaluation methodology and automated interaction classification in deployed LLM systems.

<figure>
  <img src="/assets/images/chat-bloom-diagram.jpg" alt="The Chat-Bloom Taxonomy Diagram">
  <figcaption>Figure 1: The Chat-Bloom framework used to classify interaction intent in human-LLM logs.</figcaption>
</figure>

## The Deployment: iGPT
We built and deployed **iGPT**, a custom LLM chatbot instrumented to capture interaction metadata in real-time, across two consecutive offerings (Fall 2024 and Winter 2025) of a CS1 course, collecting **8,076 prompt-response samples** from 172 of 234 enrolled students.

## The Evaluation Framework: Chat-Bloom
I first-authored **Chat-Bloom**, an evaluation taxonomy for student-AI interactions derived from Bloom's taxonomy, to classify behavioral shifts in human-LLM interaction logs. It measures, per turn, the cognitive offloading level of both student prompts and AI responses. I curated and analyzed the 8,076 prompt-response pairs, with labels validated by four coders (**Gwet's AC2 = 0.81**, linear-weighted).

To automate classification at scale, I fine-tuned **DistilBERT, BERT, and RoBERTa** and stacked them with a logistic regression meta-classifier over conversation context, reaching **81.1% accuracy** (0.70 macro-F1) versus 77.1% for the best single model, enabling systematic analysis of LLM-assisted workflow patterns across entire quarters.

## Eval Harness: PREVAIL
I built **PREVAIL**, a predictive-replay evaluation harness to measure next-turn behavioral shift in LLM-assisted workflows, testing how different model design choices affect downstream interaction patterns.

## LLM-as-a-Judge Pipeline
I built an LLM-as-a-Judge classification pipeline using OpenAI models for automated Chat-Bloom taxonomy labeling, benchmarking against the trained classifier ensemble.

### Manuscripts
* **Leo Chao**, Christiana Cho, Candice Lu, Mikayla McGrath, Troy Yeh, Misaki Rios, Ellie Yeh, Sowmiyalakshmi Ganesh, Thomas Yeh. "Chat-Bloom: A Taxonomy for Classifying Cognitive Offloading in Student-AI Interactions in CS Education." *SIGCSE Virtual 2026*, **Outstanding Paper Award**. [[Paper]](https://dl.acm.org/doi/10.1145/3795867.3830977)