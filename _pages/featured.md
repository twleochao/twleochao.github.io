---
layout: single
permalink: /featured/
title: "Research & Projects"
author_profile: true
classes: wide
feature_row:
  - icon: "fas fa-microscope"
    alt: "Reward Model Interpretability"
    title: "Reward Model Activation Patching"
    excerpt: "Reproducing and re-diagnosing attribution-patching disagreement in reward models."
    url: "/projects/rm-attribution-patching/"
    btn_label: "View Project"
    btn_class: "btn--primary"

  - icon: "fas fa-flask"
    alt: "LLM Activation Steering"
    title: "LLM Activation Steering"
    excerpt: "Inference-time SAE feature injection into Gemma's residual stream for sentiment and truthfulness steering, with LLM-as-a-Judge evaluation."
    url: "/projects/activation-steering/"
    btn_label: "View Project"
    btn_class: "btn--primary"

  - icon: "fas fa-brain"
    alt: "McAuley Lab"
    title: "McAuley Lab, UCSD"
    excerpt: "Mechanistic interpretability of music LLMs using sparse autoencoders and TransformerLens."

  - icon: "fas fa-sitemap"
    alt: "ARCALA Lab"
    title: "ARCALA Lab, UCI"
    excerpt: "LLM evaluation methodology: Chat-Bloom taxonomy, transformer classifier training, and eval harness design. Chat-Bloom: SIGCSE Virtual 2026, Outstanding Paper Award."
    url: "/projects/arcala/"
    btn_label: "View Research"
    btn_class: "btn--primary"

  - icon: "fas fa-filter"
    alt: "LLM Quality Filtering"
    title: "LSEV USA Corp"
    excerpt: "Cross-family judging and source re-grounding for LLM-extracted product claims, reaching 96% agreement with human labels."
    url: "/projects/lsev/"
    btn_label: "View Project"
    btn_class: "btn--primary"

  - icon: "fas fa-network-wired"
    alt: "MAS SDLC"
    title: "Acer: MAS SDLC"
    excerpt: "Automating the software development lifecycle with a multi-agent system on Google ADK and Vertex AI."
    url: "/projects/massdlc/"
    btn_label: "View Project"
    btn_class: "btn--primary"
---

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

<style>
  .archive__item-teaser i {
    display: block !important;
    font-size: 3.5em !important;
    color: #fff !important;
    margin-bottom: 15px;
    text-align: center;
    width: 100%;
    opacity: 0.9;
  }
  
  .btn--primary {
    background-color: #8AA391 !important;
    border-color: #8AA391 !important;
    color: #16201a !important;
  }
  .btn--primary:hover {
    background-color: #74907D !important; 
  }

  .archive__item-body {
    text-align: center !important;
  }
  
  .archive__item-excerpt {
    text-align: center !important;
    margin-bottom: 20px !important;
  }

  .archive__item-body p {
    text-align: center !important;
  }
</style>

<p style="font-size: 1.0em; color: #bbb; margin-top: 30px; margin-bottom: 40px;">
  Various personal, research, and school proejcts throughout the years. 
</p>

{% include feature_row.html%}

<div style="clear: both;"></div>

<section style="margin-top: 40px; padding-top: 25px; border-top: 1px solid #444;">
  <h2 style="color: #888; text-transform: uppercase; letter-spacing: 1px; font-size: 0.9em; margin-bottom: 15px;">Other Projects</h2>
  <ul style="color: #bbb; line-height: 1.9;">
    <li><a href="/projects/headsup/" style="color: #8AA391;">HeadsUp</a>: a low-latency poker decision engine that distills a GTO solver into an XGBoost model.</li>
    <li><a href="/projects/pdfim/" style="color: #8AA391;">PDFim</a>: an adaptive-layout terminal reader for academic papers.</li>
  </ul>
</section>
