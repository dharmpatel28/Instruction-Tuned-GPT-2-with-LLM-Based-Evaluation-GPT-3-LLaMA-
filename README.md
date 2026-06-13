**GPT-2 Instruction Fine-Tuning using Alpaca Format**

Fine-tuning GPT-2 Medium (355M parameters) on instruction-following data using the Alpaca prompt format. This project demonstrates the complete pipeline from data preparation and tokenization to model training, evaluation, response generation, and LLM-based assessment.

**Project Overview**

This project fine-tunes a pretrained GPT-2 Medium model on an instruction dataset to improve its ability to follow natural language instructions.

The workflow includes:

Loading instruction-following dataset
Converting data into Alpaca format
Dataset splitting (Train / Validation / Test)
Tokenization using GPT-2 tokenizer
Custom batching and padding
GPT-2 Medium fine-tuning
Response generation
Test evaluation
Llama-based response scoring

**Model Architecture**

Base Model: GPT-2 Medium (355M Parameters)
Framework: PyTorch
Tokenizer: GPT2Tokenizer
Optimizer: AdamW
Evaluation Model: Llama 3.1 8B Instruct

**Workflow**

                    ┌─────────────────────┐
                    │ Instruction Dataset │
                    └──────────┬──────────┘
                               │
                               ▼
                 ┌─────────────────────────┐
                 │ Alpaca Prompt Formatting│
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Train / Val / Test Split│
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ GPT-2 Tokenization      │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Custom Dataset Class    │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ DataLoader + Collation  │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ GPT-2 Medium (355M)     │
                 │ Fine-Tuning             │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Saved Fine-Tuned Model  │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Response Generation     │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Test Dataset Evaluation │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Llama 3.1 Evaluation    │
                 │ (0-5 Scoring)           │
                 └─────────────────────────┘ 


**Training Configuration**

Model: GPT-2 Medium (355M Parameters) | Optimizer: AdamW | Learning Rate: 5e-5 | Batch Size: 8 | Max Sequence Length: 1024 | Epochs: 1 | Gradient Clipping: 1.0 | Device: GPU/CPU
