# 🕵️‍♂️ AI Image Detector Telegram Bot 

An automated n8n agent that uses a Telegram bot and Google's Gemini 3 Flash model to analyze uploaded images and instantly detect if they are AI-generated or real photographs.

## 📖 Overview

This repository contains an automated workflow built in n8n that acts as an AI-content detection agent. By integrating a Telegram bot with the Gemini Vision model, it allows users to upload images directly into a chat interface. The multimodal AI then analyzes the image for generation artifacts (such as unnatural textures, structural inconsistencies, or SynthID watermarks) and strictly outputs whether the file is an `ai created image` or an `original real image`.

## ✨ Features

* **Real-Time Telegram Integration:** Users can interact with the agent natively through the Telegram app.
* **Multimodal AI Analysis:** Leverages Google Gemini 3 Flash for fast, accurate pixel-level and artifact detection.
* **Strict Output Formatting:** The agent is engineered to provide binary, zero-fluff responses for easy downstream data processing.
* **No-Code/Low-Code Architecture:** Fully built and deployable via n8n.

## 🛠️ Prerequisites

To run this agent yourself, you will need:
1.  **n8n instance:** [Self-hosted](https://docs.n8n.io/hosting/) or [n8n Cloud](https://n8n.io/cloud/).
2.  **Telegram Bot Token:** Created via [@BotFather](https://t.me/botfather) on Telegram.
3.  **Google Gemini API Key:** Generated from [Google AI Studio](https://aistudio.google.com/).

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/ai-image-detector-bot.git](https://github.com/yourusername/ai-image-detector-bot.git)
