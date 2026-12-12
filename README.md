# Multimodal AI Tourism Telegram Bot

An end-to-end Telegram bot prototype developed during a city-wide student IT hackathon in Almaty. Hosted via Google Colab and exposed through an ngrok tunnel using Telegram Webhooks, the bot takes user-uploaded photos of landmarks and uses a pre-trained Vision-Language Model (VLM) to generate contextual descriptions and travel insights, with support for custom datasets.

## Features
- Image-to-Text Recognition: Analyzes photos sent directly in Telegram and identifies visual context.
- Custom Dataset Support: Extensible pipeline allowing custom local datasets (e.g., regional landmarks, curated notes, or city-specific guides) to be integrated for more accurate local descriptions.
- Webhook & Tunnel Architecture: Uses ngrok to expose the Google Colab runtime as a public HTTPS endpoint for real-time Telegram Webhook updates.

## Tech Stack
- Language: Python
- Environment & Networking: Google Colab, ngrok (HTTPS tunneling), Telegram Webhooks
- Interface: Telegram Bot API
- AI / ML: Pre-trained Vision-Language Model + Custom Dataset Integration

## How It Works
1. A user sends a photo of a landmark to the Telegram bot.
2. Telegram forwards the update via Webhook through the ngrok tunnel to the Python backend running in Google Colab.
3. The backend passes the image (alongside custom dataset context, if configured) to the pre-trained Vision-Language Model and sends the generated description back to the chat.

## Demo
*(Optional: drag and drop a screenshot of your Telegram chat here before saving)*

## Setup & Usage
1. Open the .ipynb notebook in Google Colab.
2. Replace "YOUR_TELEGRAM_TOKEN" and "YOUR_NGROK_AUTHTOKEN" with your actual credentials.
3. *(Optional)* Load your custom dataset file in the designated data cell.
4. Run all cells to start the ngrok tunnel, register the Telegram Webhook, and launch the bot.
