# EasyPark Chatbot

> **Fine-tuned Qwen2.5-0.5B intent classifier and response generator for EasyPark, a smart parking reservation app.**

---

## Overview

This project implements a **domain-specific conversational AI chatbot** built for EasyPark, a smart parking reservation application. The chatbot is powered by two separately fine-tuned **Qwen2.5-0.5B-Instruct** models using **LoRA (Low-Rank Adaptation)**, each responsible for a distinct stage of the pipeline.

---

## How It Works

The chatbot operates as a **two-stage pipeline**:

1. **Stage 1 - Intent Classification** : The first fine-tuned model receives the user's message and classifies it into one of 13 predefined intents. A confidence score is extracted from the first generated token's probability distribution. If the confidence falls below **0.95**, the intent defaults to `App_Info`.

2. **Stage 2 - Response Generation** : The second fine-tuned model takes both the classified intent and the original user message to generate a natural, context-aware, and concise response tailored to the EasyPark domain.

---

## Supported Intents

| Intent | Description |
|---|---|
| `Book_Session` | User wants to reserve a parking spot |
| `Search_Parking_Area` | User is looking for available parking areas |
| `Check_Parking_Details` | User wants details about a specific parking |
| `View_Session_History` | User wants to see past sessions |
| `View_Current_Session` | User wants info on their active session |
| `Cancel_Session` | User wants to cancel a reservation |
| `Update_Profile` | User wants to update their account info |
| `Add_Car` | User wants to add a vehicle |
| `Delete_Car` | User wants to remove a vehicle |
| `Reset_Password` | User wants to reset their password |
| `Add_Card` | User wants to add a payment card |
| `Delete_Card` | User wants to remove a payment card |
| `App_Info` | General app info or fallback intent |

---

## Project Structure

```
EasyPark-Chatbot/
├── adapters/
│   ├── qwen_classifier_0.5b_adapter/   # LoRA adapter - classifier model
│   └── qwen_generation_0.5b_adapter/   # LoRA adapter - generator model
├── Qwen_Classifier0.5/
│   ├── classifier_dataset.jsonl        # Training dataset
│   ├── classifier_ds.xlsx              # Dataset (Excel version)
│   ├── format_data_classifier.ipynb    # Dataset formatting notebook
│   └── Classifier_training.ipynb       # Fine-tuning notebook
├── Qwen_generator0.5/
│   ├── generator_dataset.jsonl         # Training dataset
│   ├── generator_ds.xlsx               # Dataset (Excel version)
│   ├── format_data_generator.ipynb     # Dataset formatting notebook
│   └── Generator_training.ipynb        # Fine-tuning notebook
└── chatbot.ipynb                       # Full inference pipeline
```

---

## Installation

```bash
pip install torch transformers peft
```

---

## Usage

Open `chatbot.ipynb` and run all cells. The notebook loads both fine-tuned adapters, and exposes a `chatbot()` function that takes a user message and returns the intent, confidence score, and generated response.

```python
result = chatbot("I want to book a spot at Mall of Tanta tomorrow")

print(result['intent'])      # Book_Session
print(result['response'])    # Generated response
print(result['confidence'])  # 0.98...
```

---
