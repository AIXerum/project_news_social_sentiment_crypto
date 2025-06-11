# Tiny Crypto Sentiment Analysis (QLoRA Fine-Tuning)

A lightweight, cost-effective local sentiment analysis pipeline for emerging cryptocurrency assets. Built upon the [`curiousily/tiny-crypto-sentiment-analysis`](https://huggingface.co/curiousily/tiny-crypto-sentiment-analysis) model (100 M parameters distilled from LLaMA-7B), this project extends news-focused training with real-time social media signals to detect high-potential coins without relying on proprietary APIs.

---

## 🔍 Project Overview

This project enables you to:

- **Fine-tune a small LLaMA-based model** using QLoRA (4-bit quantized adapters) on both news articles and social media data.
- **Ingest and merge diverse data sources**, combining structured news feeds with unstructured Telegram and Discord discussions.
- **Run locally** on consumer-grade hardware (GPU ≥ 16 GB VRAM or CPU-only) to minimize latency and cost.
- **Generate sentiment scores** for new or low-market-cap tokens, empowering you to spot emerging trends before large markets react.
- **Trigger customizable alerts** via Telegram bots, Discord webhooks, email, or other channels when a coin’s sentiment crosses a user-defined threshold.

---

## 🎯 Motivation

Frontier models like GPT-4 or Gemini offer powerful natural-language understanding, but they come with:

- **High per-call costs**  
- **Latency due to network round trips**  
- **Dependence on external APIs**

By leveraging an open-source, distilled model locally, you enjoy:

- **Sub-dollar inference costs**  
- **Full control over your data and privacy**  
- **Instant on-premise processing**  

---

## 📊 Data Sources & Enrichment

1. **News Feed**  
   – Original training corpus (crypto news articles, market analyses).  
   – Provides factual grounding and long-form context.

2. **Telegram Channels**  
   – Public groups and supergroups discussing new token launches, memes, rumors.  
   – Captures early sentiment shifts and viral interest.

3. **Discord Servers**  
   – Community hubs for project teams, NFT drops, and DeFi protocols.  
   – Reflects real-time developer and trader chatter.

By combining these streams, the model learns to weigh both authoritative reporting and grassroots buzz.

---

## 🛠️ Fine-Tuning Approach

- **QLoRA (Quantized LoRA)** adapters reduce memory footprint, enabling fine-tuning on a single GPU with 4-bit weights.
- **Mixed-precision training** for speed and stability.
- **Balanced sampling** between news and social media data to avoid domination by either source.
- **Custom prompt templates** to align with sentiment-scoring objectives (e.g. “Evaluate the overall sentiment toward {token} based on this excerpt…”).

---

## 🚨 Inference & Alerting

- **Batch or streaming inference** to process incoming messages in near real-time.
- **Configurable sentiment thresholds** (positive, neutral, negative) per coin or group.
- **Alert dispatchers** for:
  - Telegram bot messages  
  - Discord webhooks  
  - Email notifications  

Alerts include coin name, timestamp, sentiment score, and a brief text excerpt.

---

## 🏁 Getting Started

1. **Prepare your data sources**  
   - Subscribe to news APIs or RSS feeds.  
   - Obtain Telegram/Discord API credentials for scraping.

2. **Fine-tune the model**  
   - Combine and preprocess news + social media text.  
   - Train QLoRA adapters on the merged dataset.

3. **Deploy inference**  
   - Load the fine-tuned adapters into the base model.  
   - Run streaming sentiment analysis.  
   - Configure and enable your preferred alert channels.

---

## 🌐 Why Open Source?

- **Transparency:** Inspect model behavior and data handling.  
- **Cost Control:** No usage-based billing or hidden fees.  
- **Community-Driven:** Contribute improvements, new data connectors, or alternative alert integrations.

---

## 📈 Future Enhancements

- **Additional social platforms:** Twitter/X, Reddit, Telegram voice-chat transcripts.  
- **Multilingual support** for global crypto communities.  
- **Automated retraining pipeline** to adapt to shifting market language.  
- **Dashboard visualizations** for sentiment trends over time.

---

Harness the power of open-source LLaMA derivatives and social-media insights to stay ahead in the fast-moving world of crypto. Happy tuning!
