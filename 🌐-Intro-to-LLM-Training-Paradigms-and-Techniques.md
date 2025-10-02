# Introduction to LLM Training Paradigms and Techniques

Large Language Models (LLMs) like GPT, Claude, and LLaMA are trained in stages, using different learning paradigms and techniques. This document introduces the core ideas and shows how the common acronyms fit together.

---

## 1) Learning Paradigms

- **Supervised Learning**  
  Train on **labeled data** (input paired with the correct output).  
  *Example:* Emails labeled “spam” vs. “not spam.”

- **Unsupervised Learning**  
  Train on **unlabeled data**; the model discovers structure on its own.  
  *Example:* Clustering customers by behavior.

- **Reinforcement Learning**  
  Train via **rewards/penalties** for actions taken in an environment.  
  *Example:* An agent learns to navigate a maze by trial and error.

---

## 2) The LLM Training Pipeline (High Level)

1. **Pretraining** — largely **unsupervised/self-supervised**  
2. **Fine-tuning** — **supervised**  
3. **Preference alignment** — **reinforcement learning** with human feedback

Architectural choices (like **MoE**) can be applied at various stages.

---

## 3) Stage 1: Pretraining (Unsupervised / Self-Supervised)

The model learns broad language patterns from large text corpora by predicting tokens. Labels are derived from the data itself (hence **self-supervised**).

**Key objectives/acronyms**
- **MLM — Masked Language Modeling** (e.g., BERT)  
  Mask random tokens and predict them.  
  *Example:* “The cat sat on the **[MASK]**.”
- **CLM — Causal Language Modeling** (e.g., GPT)  
  Predict the next token given previous tokens.  
  *Example:* “The cat sat on the” → “mat”.
- **NSP — Next Sentence Prediction** (used in early BERT)  
  Predict whether sentence B follows sentence A.
- **SSL — Self-Supervised Learning**  
  Umbrella term for objectives that learn from raw data without explicit labels.

**Purpose:** Build general language understanding and world knowledge.

---

## 4) Stage 2: Supervised Fine-Tuning (SFT)

After pretraining, the model is adapted to follow instructions or specialize in a domain using labeled prompt/response pairs.

**Key acronyms**
- **SFT — Supervised Fine-Tuning**  
  Instruction-following with curated Q&A or task datasets.
- **FT — Fine-Tuning**  
  General term for adapting a pretrained model to a target dataset/task.
- **PEFT — Parameter-Efficient Fine-Tuning**  
  Update only a small subset of parameters to reduce cost.
- **LoRA — Low-Rank Adaptation**  
  A PEFT method that inserts low-rank adapters to enable efficient updates.

**Purpose:** Teach task-specific behavior and improve instruction-following.

---

## 5) Stage 3: Preference Alignment (Reinforcement Learning)

Even after SFT, models may produce unhelpful or unsafe outputs. Preference alignment optimizes the model toward human-desired behavior.

**Key acronym**
- **RLHF — Reinforcement Learning from Human Feedback**  
  1) Collect multiple model outputs; humans **rank** them  
  2) Train a **reward model** on those rankings  
  3) Optimize the base model with **RL** using the reward model

**Purpose:** Make outputs more helpful, safe, and aligned with human intent.

---

## 6) Architecture Overlay: MoE

- **MoE — Mixture of Experts**  
  An architectural choice where a **gating network** routes each input to one or more specialized “experts” (subnetworks).  
  - Can be used during **pretraining**, **fine-tuning**, and/or **alignment**.  
  - Aims for efficient scaling and specialization.

---

## 7) Cheat-Sheet Table

| Stage | Learning Type | Examples (Acronyms) | Purpose |
|---|---|---|---|
| **Pretraining** | Unsupervised / Self-Supervised | **MLM, CLM, NSP, SSL** | Build broad language understanding from raw text. |
| **Supervised Fine-Tuning** | Supervised | **SFT, FT, PEFT, LoRA** | Teach instruction-following or domain specialization. |
| **Preference Alignment** | Reinforcement Learning | **RLHF** | Align behavior with human preferences/values. |
| **Architecture Choice** | Not a paradigm | **MoE** | Efficient scaling; route inputs to specialized experts. |

---

## 8) Takeaways

- **Unsupervised → Pretraining:** builds foundational knowledge.  
- **Supervised → Fine-Tuning:** teaches task/instruction behavior.  
- **Reinforcement → RLHF:** aligns outputs with human preferences.  
- **MoE:** architecture that can enhance efficiency at any stage.