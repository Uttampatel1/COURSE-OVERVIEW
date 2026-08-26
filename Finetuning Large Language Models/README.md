# Fine-Tuning Large Language Models

End-to-end notes for the **DeepLearning.AI — Fine-Tuning Large Language Models** course.

[Official Course](https://www.deeplearning.ai/courses/finetuning-large-language-models?utm_source=chatgpt.com)

---

## 🎯 Objective

Learn how to take a **pretrained LLM** and specialize it for a specific task, domain, behavior, or output format through fine-tuning.

```text
Pretrained LLM
      +
High-Quality Task Data
      ↓
Fine-Tuning
      ↓
Specialized LLM
      ↓
Evaluation
      ↓
Iteration
```

---

# 📚 Course Topics

## 1. Why Fine-Tune?

Fine-tuning is useful when prompting alone cannot reliably produce the required behavior.

Common use cases:

* Instruction following
* Classification
* Information extraction
* Summarization
* Domain-specific language
* Consistent output formats
* Specialized conversational behavior
* Style adaptation

### Fine-Tuning vs Prompting vs RAG

| Approach           | Changes Weights | External Knowledge | Best For                                  |
| ------------------ | --------------: | -----------------: | ----------------------------------------- |
| Prompt Engineering |               ❌ |                  ❌ | Instructions & behavior                   |
| RAG                |               ❌ |                  ✅ | External/changing knowledge               |
| Fine-Tuning        |               ✅ |                  ❌ | Specialized behavior                      |
| Fine-Tuning + RAG  |               ✅ |                  ✅ | Specialized + knowledge-intensive systems |

**Rule of thumb:**

```text
Need better instructions?
        ↓
Prompt Engineering

Need external/current information?
        ↓
RAG

Need consistent specialized behavior?
        ↓
Fine-Tuning
```

---

# 🧠 2. What Fine-Tuning Changes

A pretrained model contains learned parameters:

```text
θ = Model Parameters
```

Fine-tuning updates these parameters using task-specific examples.

```text
Input
  ↓
Pretrained Model
  ↓
Prediction
  ↓
Loss
  ↓
Backpropagation
  ↓
Weight Update
  ↓
Updated Model
```

Conceptually:

```text
θ_new = θ_old - η ∇L(θ)
```

Where:

* `θ` = model parameters
* `η` = learning rate
* `L` = training loss

Unlike prompt engineering, fine-tuning **actually modifies the model**.

---

# 📝 3. Instruction Fine-Tuning

Instruction fine-tuning teaches a model to map an instruction and input to the desired response.

```json
{
  "instruction": "Summarize the report.",
  "input": "The patient demonstrates...",
  "output": "The report indicates..."
}
```

The model learns:

```text
Instruction + Input
        ↓
Desired Output
```

For conversational models, data can use:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "Explain machine learning."
    },
    {
      "role": "assistant",
      "content": "Machine learning is..."
    }
  ]
}
```

The exact chat/template format must match the base model.

---

# 📊 4. Data Preparation

**Data quality is one of the most important factors in fine-tuning.**

Pipeline:

```text
Raw Data
   ↓
Cleaning
   ↓
Filtering
   ↓
Deduplication
   ↓
Quality Checking
   ↓
Formatting
   ↓
Train / Validation / Test
   ↓
Tokenization
```

### Good Dataset

Examples should be:

* Correct
* Relevant
* Consistent
* Diverse
* Representative of real usage
* High quality
* Free from unnecessary noise

### Important Principle

```text
High-quality data
       >
Large quantity of poor-quality data
```

---

# 🔀 5. Train / Validation / Test

Keep evaluation data separate from training data.

```text
Dataset
 ├── Train       → Learn parameters
 ├── Validation  → Tune / iterate
 └── Test        → Final evaluation
```

Example:

```text
80% Train
10% Validation
10% Test
```

The exact split can vary by project.

### ⚠️ Data Leakage

Never allow test information to influence training.

```text
Training Data ──────► Model
Validation Data ────► Development
Test Data ──────────► Final Evaluation
```

---

# ⚙️ 6. Training Process

Typical training loop:

```text
Dataset
   ↓
Tokenizer
   ↓
Batch
   ↓
Forward Pass
   ↓
Loss
   ↓
Backpropagation
   ↓
Optimizer
   ↓
Weight Update
   ↓
Repeat
```

### Important Hyperparameters

| Parameter             | Purpose                     |
| --------------------- | --------------------------- |
| Learning Rate         | Controls update size        |
| Batch Size            | Examples processed per step |
| Epochs                | Number of dataset passes    |
| Max Sequence Length   | Maximum token length        |
| Weight Decay          | Regularization              |
| Gradient Accumulation | Simulates larger batches    |

---

# 📉 7. Loss & Overfitting

Training loss measures how well the model fits the training data.

```text
Lower Training Loss
        ≠
Automatically Better Model
```

Watch both training and validation behavior.

```text
Training Loss     ↓↓↓
Validation Loss   ↓ then ↑
                      ↑
                  Overfitting
```

Possible solutions:

* Reduce epochs
* Adjust learning rate
* Improve dataset
* Add diverse examples
* Regularization
* Early stopping

---

# 🚀 8. Parameter-Efficient Fine-Tuning

For large LLMs, updating every parameter can require substantial GPU memory.

**PEFT** reduces the number of trainable parameters.

Important techniques:

* LoRA
* QLoRA
* Adapter-based methods

Conceptually:

```text
Large Frozen Model
       +
Small Trainable Adapter
       ↓
Fine-Tuned Model
```

Benefits:

* Lower GPU memory
* Lower training cost
* Faster experimentation
* Smaller model artifacts
* Easier deployment

---

# 🧪 9. Evaluation

Always evaluate against a **baseline**.

```text
Base Model
     vs
Prompted Model
     vs
Fine-Tuned Model
```

Depending on the task:

### Classification

* Accuracy
* Precision
* Recall
* F1
* ROC-AUC

### Generation

* ROUGE
* BLEU
* Exact Match
* Perplexity

### LLM Applications

* Correctness
* Relevance
* Helpfulness
* Instruction following
* Safety
* Human evaluation

**Use metrics that reflect the real application.**

---

# 🔍 10. Error Analysis

Evaluation tells you **how well** the model performs.

Error analysis tells you **why it fails**.

Example:

```text
100 Test Samples
      │
      ├── 85 Correct
      │
      └── 15 Errors
             │
             ├── Formatting
             ├── Reasoning
             ├── Missing information
             └── Ambiguous examples
```

Then improve the dataset based on actual failure modes.

```text
Errors
  ↓
Categorize
  ↓
Find Root Cause
  ↓
Create Better Examples
  ↓
Retrain
  ↓
Evaluate
```

---

# 🔄 11. Fine-Tuning Is an Iterative Process

Do not think:

```text
Train → Deploy
```

Think:

```text
Baseline
   ↓
Fine-Tune
   ↓
Evaluate
   ↓
Error Analysis
   ↓
Improve Data / Hyperparameters
   ↓
Fine-Tune Again
   ↓
Evaluate Again
```

The quality of the **iteration loop** often matters more than the first training run.

---

# 🏗️ 12. Complete Production Workflow

```text
                 Define Problem
                       ↓
                 Build Baseline
                       ↓
              Prompt Engineering
                       ↓
                  Consider RAG
                       ↓
              Decide on Fine-Tuning
                       ↓
                Collect Dataset
                       ↓
               Clean & Validate
                       ↓
                Format Examples
                       ↓
              Train/Val/Test Split
                       ↓
                Select Base Model
                       ↓
             Configure Fine-Tuning
                       ↓
               Train / Fine-Tune
                       ↓
                  Evaluation
                       ↓
                 Error Analysis
                       ↓
             Improve Data/Training
                       ↓
                    Retrain
                       ↓
              Final Test Evaluation
                       ↓
                   Deployment
                       ↓
                  Monitoring
                       ↓
                    Iterate
```

---

# 🏥 13. Example: Medical AI

Suppose the task is converting radiology reports into structured information.

### Input

```text
CT demonstrates mild ventricular enlargement.
No acute intracranial hemorrhage.
```

### Desired Output

```json
{
  "ventricular_enlargement": true,
  "severity": "mild",
  "acute_hemorrhage": false
}
```

Training examples:

```text
Medical Report → Structured Output
Medical Report → Structured Output
Medical Report → Structured Output
...
```

Fine-tuning can teach the model the **desired task and output format**.

For medical applications, however, evaluation, data quality, privacy, safety, and human oversight require substantially more rigor than a typical demo.

---

# 🛠️ 14. Python Ecosystem

A common modern stack is:

```text
Python
 │
 ├── PyTorch
 ├── Hugging Face Transformers
 ├── Hugging Face Datasets
 ├── PEFT
 │    ├── LoRA
 │    └── QLoRA
 ├── Accelerate
 └── Evaluation Frameworks
```

Typical architecture:

```text
Dataset
   ↓
Tokenizer
   ↓
Base LLM
   ↓
SFT / PEFT
   ↓
LoRA / QLoRA
   ↓
Evaluation
   ↓
Inference
   ↓
Deployment
```

---

# 📁 15. Recommended Project Structure

```text
llm-finetuning/
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── train.jsonl
│   ├── validation.jsonl
│   └── test.jsonl
│
├── configs/
│   └── training.yaml
│
├── src/
│   ├── prepare_data.py
│   ├── train.py
│   ├── evaluate.py
│   └── inference.py
│
├── notebooks/
│   ├── data_analysis.ipynb
│   ├── training.ipynb
│   └── evaluation.ipynb
│
├── models/
├── evaluation/
├── requirements.txt
└── README.md
```

---

# ✅ 16. Practical Checklist

* [ ] Define the task
* [ ] Define success metrics
* [ ] Build a baseline
* [ ] Try prompting
* [ ] Consider RAG
* [ ] Decide whether fine-tuning is justified
* [ ] Select a base model
* [ ] Collect high-quality data
* [ ] Clean and deduplicate data
* [ ] Format instruction examples
* [ ] Split train/validation/test
* [ ] Check for data leakage
* [ ] Tokenize
* [ ] Configure training
* [ ] Fine-tune
* [ ] Evaluate
* [ ] Perform error analysis
* [ ] Compare against baseline
* [ ] Iterate
* [ ] Final test evaluation
* [ ] Deploy and monitor

---

# 🧠 Key Takeaways

1. **Fine-tuning changes model weights; prompting does not.**
2. **Use the simplest approach that solves the problem.**
3. **RAG is better for external/changing knowledge.**
4. **Fine-tuning is useful for specialized behavior and task performance.**
5. **High-quality data is critical.**
6. **Always establish a baseline.**
7. **Keep validation and test data separate.**
8. **Watch for overfitting and data leakage.**
9. **Use LoRA/QLoRA when full fine-tuning is too expensive.**
10. **Evaluation and error analysis drive iteration.**
11. **Fine-tuning is an iterative engineering process, not a one-shot training job.**

## ⭐ Core Mental Model

```text
Problem
  ↓
Baseline
  ↓
Prompt / RAG
  ↓
Fine-Tuning Decision
  ↓
High-Quality Data
  ↓
Training
  ↓
Evaluation
  ↓
Error Analysis
  ↓
Iteration
  ↓
Deployment
  ↓
Monitoring
  ↓
Continuous Improvement
```

> **Fine-tune when the expected performance improvement justifies the additional data, compute, engineering, and maintenance cost.**
