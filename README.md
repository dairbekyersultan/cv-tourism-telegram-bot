# Almaty Landmark Recognition Telegram Bot (Fine-Tuned EfficientNet-B0)

An end-to-end Computer Vision Telegram bot developed during a city-wide student IT hackathon in Almaty. The system uses a fine-tuned EfficientNet-B0 model trained in PyTorch on a custom dataset of Almaty landmarks to classify user-uploaded photos and return multilingual travel descriptions (English, Kazakh, and Russian).

## Key Features
- Custom Computer Vision Model: Fine-tuned efficientnet_b0 (timm) on 8 landmark classes (233 images across Kok Tobe, Central Mosque, Ascension Cathedral, First President's Park, etc.), achieving 83.0% validation accuracy over 10 epochs.
- Data Augmentation & Training Pipeline: Implemented stratified train/val splitting (80/20), image augmentations (random flips, rotations, color jitter), AdamW optimization, and Cosine Annealing learning rate scheduling.
- Multilingual Travel Guide: Delivers rich contextual historical and tourist information in Russian, Kazakh, and English.
- Extensible Dataset Architecture: Folder-based dataset loader (ImageDataset) allowing new landmark classes and images to be added and retrained effortlessly.
- Webhook & Tunnel Deployment: Hosted in Google Colab and exposed via ngrok HTTPS tunneling to handle real-time Telegram Bot Webhook updates.

## Tech Stack
- Language: Python
- Deep Learning & CV: PyTorch, timm (efficientnet_b0), torchvision, scikit-learn, PIL
- Deployment & Networking: Google Colab (Tesla T4 GPU), pyngrok, Telegram Bot API (Webhooks)

## Model Performance
- Architecture: efficientnet_b0 (4.01M parameters)
- Dataset: 233 images across 8 Almaty landmark classes (Train: 186 / Val: 47)
- Best Validation Accuracy: 82.98% (Epoch 4–10)

## How It Works
1. A user sends a photo of an Almaty landmark to the Telegram bot and selects their preferred language (RU / KZ / EN).
2. Telegram forwards the image via Webhook through the ngrok tunnel to the Python backend in Google Colab.
3. The fine-tuned EfficientNet-B0 model classifies the landmark and returns the corresponding multilingual guide.

## Setup & Usage
1. Open the .ipynb notebook in Google Colab (GPU runtime recommended).
2. Mount Google Drive and point TRAIN_DIR to your image dataset folder (organized by class subdirectories).
3. Replace "YOUR_TELEGRAM_TOKEN" and "YOUR_NGROK_AUTHTOKEN" with your actual credentials.
4. Run all cells to train the model, launch the ngrok tunnel, and start the Telegram bot.
