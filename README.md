# Personalized User Text Generation using PPlug, StyleVector and a Combined Approach

This repository contains the implementation and evaluation of three personalization methods for Large Language Models (LLMs):

- **PPlug**
- **StyleVector**
- **Combined Approach (PPlug + StyleVector)**

The project evaluates whether combining input-level and activation-level personalization improves generation quality on the **LaMP (Language Model Personalization)** benchmark.

---

## Project Overview

Personalization methods attempt to adapt an LLM's responses to an individual user's writing style.

This project implements and compares:

| Method | Personalization Mechanism |
|---------|--------------------------|
| **PPlug** | Learns a personalized soft prompt (soft token) prepended to the input embeddings. |
| **StyleVector** | Computes a user style representation and injects it into the model using a forward hook on an intermediate transformer layer. |
| **Combined** | Simultaneously applies PPlug and StyleVector during generation. |

---

## Dataset

Used part of the LaMP dataset:
- LaMP 7 (Personalized Tweet Paraphrasing)
- LaMP 5 (Personalized Scholarly Title Generation)
- LaMP 2 (Personalized Movie Tagging)

--- 

## Evaluation Metrics:

| Task | Metrics |
|------|---------|
| LaMP-2 (classification) | Accuracy, Macro-F1 |
| LaMP-5 (generation) | ROUGE-1, ROUGE-L, BERTScore F1 |
| LaMP-7 (generation) | ROUGE-1, ROUGE-L, BERTScore F1 |

---

## Models used: 

- Qwen/Qwen2.5-1.5B-Instruct
- HuggingFaceTB/SmolLM2-1.7B-Instruct
- meta-llama/Llama-3.2-1B-Instruct


