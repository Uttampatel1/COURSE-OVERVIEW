# Fine-Tuning Large Language Models

> End-to-end notes and practical summary of the **DeepLearning.AI — Fine-Tuning Large Language Models** course.

**Course:** [Fine-Tuning Large Language Models](https://www.deeplearning.ai/courses/finetuning-large-language-models)
**Instructor:** Sharon Zhou
**Level:** Intermediate
**Duration:** ~1 hour 25 minutes
**Lessons:** 9
**Code Examples:** 6

---

## 1. Course Overview

Fine-tuning is the process of taking an already pretrained language model and training it further on a task-specific dataset.

Instead of training an LLM from scratch, we start with a model that already understands language and has learned general representations.

We then update its parameters using our own examples so that it becomes better suited for a particular:

* Task
* Domain
* Style
* Output format
* Instruction-following behavior
* Specialized application

The central idea of this course is:

```text
Pretrained LLM
     │
     ▼
Task / Domain Dataset
     │
     ▼
Fine-Tuning
     │
     ▼
Specialized LLM
     │
     ▼
Evaluation
     │
     ▼
Iteration
     │
     └──────► Better Dataset / Hyperparameters / Model
```

The course specifically teaches when fine-tuning is appropriate, how to prepare the data, how to train the model, and how to evaluate the resulting model.

---

# 2. Learning Objectives

By completing the course, you should understand:

* What fine-tuning is
* Why fine-tuning is useful
* When to fine-tune an LLM
* How fine-tuning differs from prompt engineering
* How fine-tuning differs from Retrieval-Augmented Generation (RAG)
* What instruction fine-tuning is
* How to construct a fine-tuning dataset
* How training changes model weights
* How to evaluate a fine-tuned model
* How to iterate based on evaluation results
* How to decide whether fine-tuning is worth doing for a real project

---

# 3. The LLM Training Lifecycle

A useful mental model is:

```text
                    LLM DEVELOPMENT
                          │
        ┌─────────────────┼──────────────────┐
        │                 │                  │
        ▼                 ▼                  ▼
   Pretraining       Fine-Tuning        Prompting / RAG
        │                 │                  │
        ▼                 ▼                  ▼
 General knowledge   Specialized        Application
                      behavior           behavior
```

### Pretraining

Pretraining teaches a model general language capabilities using extremely large datasets.

```text
Massive Dataset
      │
      ▼
Next-token prediction
      │
      ▼
Pretrained Base Model
```

This requires enormous computational resources.

### Fine-tuning

Fine-tuning starts with an existing pretrained model.

```text
Pretrained Model
      +
Task-specific Dataset
      ↓
Fine-Tuning
      ↓
Specialized Model
```

The model's weights are updated.

### Prompt Engineering

Prompt engineering does not modify the model weights.

```text
Same Model
    +
Better Prompt
    ↓
Different Output
```

### RAG

RAG provides external information to the model at inference time.

```text
User Query
    │
    ▼
Retriever
    │
    ▼
Relevant Documents
    │
    ▼
LLM
    │
    ▼
Answer
```

RAG is especially useful when the problem is access to external or changing information.

---

# 4. Fine-Tuning vs Prompt Engineering vs RAG

| Method             | Changes Weights? | Uses External Data at Runtime? | Best For                             |
| ------------------ | ---------------: | -----------------------------: | ------------------------------------ |
| Prompt Engineering |               No |                             No | Changing instructions/behavior       |
| RAG                |               No |                            Yes | Knowledge retrieval                  |
| Fine-Tuning        |              Yes |                Not necessarily | Specialized behavior                 |
| Pretraining        |              Yes |                             No | Building general language capability |

A practical decision process:

```text
Do you need better instructions?
        │
        ├── Yes → Try Prompt Engineering
        │
        ▼
Do you need external / changing knowledge?
        │
        ├── Yes → Consider RAG
        │
        ▼
Do you need specialized behavior, style,
format, or task performance?
        │
        └── Yes → Consider Fine-Tuning
```

Importantly, these approaches are not mutually exclusive.

A production system can use:

```text
Fine-Tuned LLM
      +
RAG
      +
Prompt Engineering
```

---

# 5. Lesson 1 — Introduction

The introduction establishes the purpose of fine-tuning.

The most important concept is that you usually **do not need to train an LLM from scratch**.

Instead:

```text
Existing pretrained model
          +
Your high-quality examples
          ↓
Fine-tuned model
```

Fine-tuning can modify:

* Behavior
* Response style
* Task performance
* Output structure
* Instruction following
* Domain-specific patterns

The course therefore treats fine-tuning as a form of **transfer learning**.

---

# 6. Lesson 2 — Why Fine-Tune?

This lesson answers the most important practical question:

> **Why should I fine-tune instead of simply using the existing model?**

Fine-tuning can be useful when you repeatedly need a particular behavior.

Examples:

### Classification

```text
Input:
Patient report

Output:
NORMAL / ABNORMAL
```

### Structured extraction

```text
Input:
Clinical report

Output:
{
    "finding": "...",
    "severity": "...",
    "location": "..."
}
```

### Style adaptation

```text
Input:
Technical information

Output:
Organization-specific format
```

### Task specialization

```text
General LLM
     ↓
Fine-tuning
     ↓
Medical report summarization model
```

The important lesson is that fine-tuning is valuable when the desired behavior can be demonstrated through examples.

---

# 7. What Fine-Tuning Actually Changes

A language model contains parameters/weights.

During normal inference:

```text
Input
  ↓
Model
  ↓
Output
```

The weights remain unchanged.

During fine-tuning:

```text
Input
  ↓
Model
  ↓
Prediction
  ↓
Loss
  ↓
Gradients
  ↓
Weight Update
  ↓
Updated Model
```

Conceptually:

```text
θ_new = θ_old - η ∇L(θ)
```

where:

* `θ` = model parameters
* `L` = training loss
* `η` = learning rate
* `∇L` = gradient

Therefore, unlike prompting, fine-tuning actually changes the model.

---

# 8. Lesson 3 — Where Fine-Tuning Fits In

Fine-tuning exists within the broader LLM development lifecycle.

A simplified lifecycle is:

```text
                    LLM
                     │
          ┌──────────┴──────────┐
          │                     │
     Pretraining            Post-training
                                │
                    ┌───────────┴───────────┐
                    │                       │
              Fine-Tuning                  RL
                    │
                    ▼
             Specialized Model
```

A key engineering principle is:

> **Do not fine-tune simply because you can.**

Start with the simplest technique that solves the problem.

A reasonable progression is:

```text
Prompt Engineering
        ↓
Few-shot Prompting
        ↓
RAG
        ↓
Fine-Tuning
        ↓
Fine-Tuning + RAG
```

The correct choice depends on the problem.

---

# 9. Lesson 4 — Instruction Fine-Tuning

Instruction fine-tuning teaches a model to follow instructions.

Instead of simply giving the model raw text, we provide examples such as:

```text
Instruction:
Summarize the following report.

Input:
The patient demonstrates...

Output:
The report indicates...
```

A dataset can therefore have the structure:

```json
{
  "instruction": "Summarize the report.",
  "input": "Patient demonstrates...",
  "output": "The report indicates..."
}
```

The model learns the relationship:

```text
Instruction + Input
        ↓
Desired Output
```

---

## Instruction-Tuning Objective

The objective is generally to minimize the difference between the expected response and the model's generated response.

Conceptually:

```text
Training Example
      │
      ▼
Input + Instruction
      │
      ▼
LLM
      │
      ▼
Predicted Tokens
      │
      ▼
Compare with Target Tokens
      │
      ▼
Loss
      │
      ▼
Backpropagation
      │
      ▼
Update Weights
```

This is commonly implemented using next-token prediction / language-modeling loss over the target response.

---

# 10. Lesson 5 — Data Preparation

Data quality is one of the most important parts of fine-tuning.

A useful principle is:

> **High-quality data is usually more valuable than simply having more data.**

A typical pipeline:

```text
Raw Data
   ↓
Cleaning
   ↓
Filtering
   ↓
Formatting
   ↓
Deduplication
   ↓
Quality Control
   ↓
Train / Validation / Test Split
   ↓
Tokenization
   ↓
Fine-Tuning
```

---

## 10.1 Dataset Quality

Good examples should be:

* Correct
* Relevant
* Consistent
* Representative
* Diverse
* Clearly formatted
* Free from unnecessary noise

Bad examples can teach the model undesirable behavior.

```text
Bad Dataset
    ↓
Bad Fine-Tuning
    ↓
Bad Model
```

---

## 10.2 Data Formatting

A common instruction format is:

```json
{
  "instruction": "Classify the sentiment.",
  "input": "The product is excellent.",
  "output": "positive"
}
```

For conversational data:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "What is machine learning?"
    },
    {
      "role": "assistant",
      "content": "Machine learning is..."
    }
  ]
}
```

The exact format depends on the model and training framework.

---

# 11. Train / Validation / Test Split

The dataset should not simply be used entirely for training.

A typical structure is:

```text
Dataset
   │
   ├── Training Set
   │       └── Model learns
   │
   ├── Validation Set
   │       └── Model selection / iteration
   │
   └── Test Set
           └── Final evaluation
```

For example:

```text
80% → Training
10% → Validation
10% → Test
```

The exact proportions are not fixed.

The important principle is to maintain a genuinely held-out evaluation set.

---

# 12. Avoid Data Leakage

Data leakage occurs when information from the evaluation data influences training.

For example:

```text
Training Data
      +
Test Data
      ↓
Training
      ↓
Evaluation
```

is invalid if the test examples were included during training.

Instead:

```text
Training ──────────────► Model

Validation ────────────► Iteration

Test ──────────────────► Final Evaluation
```

The test set should remain unseen until the final evaluation.

---

# 13. Lesson 6 — Training Process

The training process follows the standard machine-learning optimization loop.

```text
Initialize pretrained model
          ↓
Load training dataset
          ↓
Tokenize examples
          ↓
Forward pass
          ↓
Calculate loss
          ↓
Backpropagation
          ↓
Optimizer update
          ↓
Repeat
```

---

## Epoch

An epoch represents one complete pass through the training dataset.

```text
Dataset
  ↓
Epoch 1
  ↓
Epoch 2
  ↓
Epoch 3
```

Too few epochs:

```text
Underfitting
```

Too many epochs:

```text
Overfitting
```

---

# 14. Important Fine-Tuning Hyperparameters

Important parameters include:

### Learning Rate

Controls the size of weight updates.

```text
Small LR
  → slower learning

Large LR
  → faster but potentially unstable learning
```

### Batch Size

Number of examples processed together.

```text
Batch size = 8

Example 1 ┐
Example 2 │
Example 3 │
...       ├──► Gradient update
Example 8 ┘
```

### Number of Epochs

Controls how many times the dataset is processed.

### Maximum Sequence Length

Controls the maximum number of tokens processed.

### Weight Decay

Can help regularize training.

### Gradient Accumulation

Allows effective larger batch sizes when GPU memory is limited.

---

# 15. Training Loss

Training loss indicates how well the model predicts the training targets.

A simplified objective:

```text
Loss = CrossEntropy(Target Tokens, Predicted Tokens)
```

Conceptually:

```text
Lower Loss
     ↓
Better fit to training data
```

But:

> Lower training loss does not automatically mean a better model.

You also need validation and task-specific evaluation.

---

# 16. Overfitting

Fine-tuning can cause the model to memorize the training dataset.

Typical behavior:

```text
Training Loss
      ↓
      ↓
      ↓
Very Low

Validation Loss
      ↓
      ↑
      ↑
Increasing
```

This indicates overfitting.

Potential solutions:

* Better data
* More diverse data
* Fewer epochs
* Lower learning rate
* Regularization
* Early stopping
* Better train/validation split

---

# 17. Parameter-Efficient Fine-Tuning

For large models, updating every parameter can be computationally expensive.

Parameter-efficient fine-tuning (PEFT) reduces the number of trainable parameters.

A major technique is:

```text
LoRA
```

Instead of modifying all model weights:

```text
Original Model
     +
Small Trainable Parameters
     ↓
Fine-Tuned Model
```

This can significantly reduce:

* GPU memory requirements
* Training cost
* Storage requirements
* Training time

For practical LLM engineering, PEFT techniques such as LoRA are important extensions to the basic fine-tuning workflow.

---

# 18. Lesson 7 — Evaluation and Iteration

This is one of the most important parts of the course.

Fine-tuning should not be:

```text
Train once
   ↓
Deploy
```

Instead:

```text
Dataset
   ↓
Fine-Tune
   ↓
Evaluate
   ↓
Analyze Errors
   ↓
Improve Dataset / Training
   ↓
Fine-Tune Again
   ↓
Evaluate Again
```

This is the **iteration loop**.

---

# 19. Evaluation Strategy

Evaluation should be designed around the actual application.

Possible metrics include:

### Classification

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC

### Text Generation

* ROUGE
* BLEU
* Perplexity
* Exact match

### LLM Applications

Human evaluation can be useful for:

* Helpfulness
* Correctness
* Relevance
* Style
* Safety
* Instruction following

For production systems, task-specific evaluation is usually more meaningful than relying on a single generic benchmark.

---

# 20. Compare Against a Baseline

Always compare the fine-tuned model against a baseline.

For example:

```text
Baseline LLM
     │
     ├── Prompt Engineering
     │
     └── Fine-Tuned LLM
```

Then compare:

```text
                 Accuracy
Baseline            82%
Prompted            85%
Fine-Tuned          91%
```

If fine-tuning only improves performance slightly while dramatically increasing cost and complexity, it may not be worthwhile.

---

# 21. Error Analysis

Evaluation tells you **how much** the model improved.

Error analysis helps determine **why** it fails.

Example:

```text
100 test examples
      │
      ├── 85 correct
      │
      └── 15 incorrect
              │
              ├── 5 formatting errors
              ├── 4 reasoning errors
              ├── 3 missing information
              └── 3 ambiguous examples
```

Now you can improve the dataset specifically for those failure modes.

This produces a much stronger development loop:

```text
Errors
  ↓
Error Categories
  ↓
Root Causes
  ↓
Better Training Examples
  ↓
Retraining
  ↓
Evaluation
```

---

# 22. Dataset → Model Feedback Loop

A mature fine-tuning workflow looks like:

```text
                 ┌───────────────────┐
                 │    Real Users     │
                 └─────────┬─────────┘
                           ↓
                     Model Outputs
                           ↓
                       Evaluation
                           ↓
                      Error Analysis
                           ↓
                  ┌────────┴────────┐
                  ↓                 ↓
             Better Data      Better Training
                  │                 │
                  └────────┬────────┘
                           ↓
                     Fine-Tuning
                           ↓
                      New Model
                           │
                           └──────────► Evaluation
```

This is more valuable than simply running a single training job.

---

# 23. Lesson 8 — Considerations for Getting Started

The course emphasizes that fine-tuning has become more accessible, but you should still consider:

### 1. Do you actually need it?

Try simpler approaches first.

### 2. Do you have enough high-quality data?

Poor data can produce poor fine-tuning results.

### 3. Is the expected improvement worth the cost?

Consider:

```text
Training Cost
+
Engineering Cost
+
Deployment Cost
+
Maintenance Cost
```

versus:

```text
Performance Improvement
```

### 4. Can you evaluate the model?

Without a reliable evaluation set, you cannot confidently determine whether fine-tuning helped.

---

# 24. Complete Fine-Tuning Pipeline

The entire course can be summarized as:

```text
                    START
                      │
                      ▼
              Define the Problem
                      │
                      ▼
          Establish a Baseline Model
                      │
                      ▼
       Try Prompt Engineering / RAG
                      │
                      ▼
              Need Fine-Tuning?
                 │          │
                No         Yes
                 │          │
                 ▼          ▼
              Deploy    Collect Data
                            │
                            ▼
                       Clean Data
                            │
                            ▼
                     Format Examples
                            │
                            ▼
                 Train / Val / Test Split
                            │
                            ▼
                     Select Base Model
                            │
                            ▼
                     Configure Training
                            │
                            ▼
                       Fine-Tune
                            │
                            ▼
                        Evaluate
                            │
                            ▼
                      Error Analysis
                            │
                            ▼
                   Is Performance Good?
                      │            │
                     No           Yes
                      │            │
                      ▼            ▼
                Improve Data     Deploy
                / Training          │
                      │             ▼
                      └──────► Monitor
                                    │
                                    ▼
                              Collect Errors
                                    │
                                    └────► Iterate
```

---

# 25. Practical Example — Medical AI

A useful application for specialized LLM fine-tuning is medical text processing.

Suppose we want:

```text
Radiology Report
       ↓
LLM
       ↓
Structured Findings
```

Example:

```text
Input:

"CT demonstrates mild bilateral ventricular enlargement.
No acute intracranial hemorrhage."

Output:

{
  "ventricular_enlargement": true,
  "hemorrhage": false,
  "severity": "mild"
}
```

A fine-tuning dataset could contain thousands of examples:

```text
Report → Structured Output
Report → Structured Output
Report → Structured Output
...
```

The model learns the desired output behavior.

However, for medical applications, evaluation must be especially rigorous because incorrect outputs can have significant consequences.

---

# 26. Fine-Tuning vs RAG for Medical Applications

Consider two different problems.

### Problem A — Medical Knowledge

> "What are the latest treatment guidelines?"

RAG is often appropriate because the information changes over time.

```text
Medical Guidelines
       ↓
Retriever
       ↓
Relevant Evidence
       ↓
LLM
```

### Problem B — Consistent Report Formatting

> Convert radiology reports into a fixed JSON structure.

Fine-tuning can be appropriate:

```text
Radiology Report
       ↓
Fine-Tuned LLM
       ↓
Structured JSON
```

### Problem C — Both

A production system could combine them:

```text
Fine-Tuned LLM
      +
Medical RAG
      +
Prompt Engineering
      ↓
Medical AI Application
```

---

# 27. Key Concepts to Remember

## Fine-Tuning

Updates model parameters using task-specific examples.

```text
Pretrained Model + Dataset → Updated Model
```

## Instruction Fine-Tuning

Teaches the model to follow instructions using input/output examples.

```text
Instruction + Input → Desired Output
```

## Prompt Engineering

Changes the prompt, not model weights.

## RAG

Provides external knowledge during inference.

## Training Data

Used to update the model.

## Validation Data

Used during development and iteration.

## Test Data

Used for final unbiased evaluation.

## Loss

Measures training error.

## Epoch

One pass through the training dataset.

## Overfitting

Model performs well on training data but poorly on unseen data.

## Evaluation

Determines whether the fine-tuned model actually improved.

## Error Analysis

Determines why the model fails.

## Iteration

Uses evaluation results to improve the next training run.

---

# 28. Most Important Engineering Lessons

### Lesson 1 — Fine-tuning is not always the answer

Do not automatically fine-tune.

Start with:

```text
Prompt → RAG → Fine-Tuning
```

depending on the problem.

---

### Lesson 2 — Data quality matters enormously

```text
Better Data
    >
More Data
```

in many practical fine-tuning scenarios.

---

### Lesson 3 — Define evaluation before training

You should know:

```text
"What does success mean?"
```

before running the training job.

---

### Lesson 4 — Always have a baseline

You need to know whether fine-tuning actually improved the system.

```text
Baseline
   vs
Fine-Tuned
```

---

### Lesson 5 — Fine-tuning is iterative

The first training run is rarely the end.

```text
Train
 ↓
Evaluate
 ↓
Analyze
 ↓
Improve
 ↓
Train Again
```

---

### Lesson 6 — Bigger models are not automatically better

A smaller fine-tuned model can sometimes outperform a larger general-purpose model on a narrow task.

This can create benefits in:

* Latency
* Cost
* Memory usage
* Deployment
* Privacy
* Throughput

---

# 29. Practical Python Ecosystem

Although the course focuses on concepts and practical examples, a modern Python fine-tuning stack commonly includes:

```text
Python
 │
 ├── PyTorch
 │
 ├── Hugging Face Transformers
 │
 ├── Hugging Face Datasets
 │
 ├── PEFT
 │     └── LoRA / QLoRA
 │
 ├── Accelerate
 │
 └── Evaluation Tools
```

A typical architecture:

```text
Dataset
   ↓
Hugging Face Datasets
   ↓
Tokenizer
   ↓
Transformers Model
   ↓
PEFT / LoRA
   ↓
Trainer / Training Loop
   ↓
Evaluation
   ↓
Model Artifact
```

The exact libraries and APIs can change, so production implementations should follow the documentation for the specific model and framework being used.

---

# 30. Suggested Project Structure

A practical fine-tuning project can be organized as:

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
│   └── training_config.yaml
│
├── src/
│   ├── data_preparation.py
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
│
├── evaluation/
│   ├── metrics.py
│   └── error_analysis.py
│
├── README.md
└── requirements.txt
```

---

# 31. End-to-End Checklist

* [ ] Define the task
* [ ] Define success metrics
* [ ] Establish a baseline
* [ ] Try prompt engineering
* [ ] Determine whether RAG is required
* [ ] Decide whether fine-tuning is justified
* [ ] Select a pretrained model
* [ ] Collect high-quality examples
* [ ] Clean the dataset
* [ ] Remove duplicates
* [ ] Validate examples
* [ ] Format instruction/response pairs
* [ ] Create train/validation/test splits
* [ ] Check for data leakage
* [ ] Tokenize the dataset
* [ ] Configure training
* [ ] Select appropriate learning rate
* [ ] Select batch size
* [ ] Select number of epochs
* [ ] Consider PEFT/LoRA for large models
* [ ] Run fine-tuning
* [ ] Monitor training loss
* [ ] Evaluate on validation data
* [ ] Perform error analysis
* [ ] Compare against baseline
* [ ] Improve the dataset/training configuration
* [ ] Retrain
* [ ] Evaluate on the held-out test set
* [ ] Deploy only after sufficient validation
* [ ] Monitor production performance
* [ ] Collect failure cases
* [ ] Continue the improvement loop

---

# 32. One-Page Mental Model

Remember the entire course using this:

```text
                 FINE-TUNING LLMs
                       │
                       ▼
              1. DEFINE THE TASK
                       │
                       ▼
              2. BUILD BASELINE
                       │
                       ▼
         3. PROMPT / RAG FIRST
                       │
                       ▼
              4. NEED FT?
                       │
                       ▼
              5. COLLECT DATA
                       │
                       ▼
              6. CLEAN + FORMAT
                       │
                       ▼
            7. TRAIN / VAL / TEST
                       │
                       ▼
              8. FINE-TUNE MODEL
                       │
                       ▼
                9. EVALUATE
                       │
                       ▼
              10. ERROR ANALYSIS
                       │
                       ▼
               11. ITERATE
                       │
                       ▼
                  12. DEPLOY
                       │
                       ▼
                 13. MONITOR
                       │
                       └──────► ITERATE
```

---

# 33. Final Takeaway

The most important lesson from **Fine-Tuning Large Language Models** is not simply how to run a training command.

It is how to think about fine-tuning as an **engineering optimization problem**.

The correct workflow is:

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
```

Fine-tuning is most useful when you need a model to consistently perform a specialized task or exhibit a particular behavior that prompting or retrieval alone cannot reliably achieve.

The core principle is:

> **Don't fine-tune because the model can be fine-tuned. Fine-tune when the expected improvement justifies the data, compute, engineering, and maintenance cost.**

---

## 34. Course Resources

* **Official course:** [DeepLearning.AI — Fine-Tuning Large Language Models](https://www.deeplearning.ai/courses/finetuning-large-language-models)
* **Learning platform:** [DeepLearning.AI Learn](https://learn.deeplearning.ai/)

The official course describes the main outcomes as understanding when to apply fine-tuning, preparing fine-tuning data, and training/evaluating an LLM on that data.

---

## 35. Next Step After This Course

After understanding this course, a practical progression is:

```text
Fine-Tuning Fundamentals
          ↓
Hugging Face Transformers
          ↓
Supervised Fine-Tuning (SFT)
          ↓
PEFT
          ↓
LoRA
          ↓
QLoRA
          ↓
Evaluation
          ↓
LLMOps
          ↓
Preference Optimization / RLHF
          ↓
Production LLM Systems
```

For hands-on development, the next major skill is to implement a complete pipeline:

```text
Dataset
   ↓
Tokenizer
   ↓
Base LLM
   ↓
SFT
   ↓
LoRA / QLoRA
   ↓
Evaluation
   ↓
Error Analysis
   ↓
Inference
   ↓
Deployment
```

That transforms the conceptual knowledge from this course into practical **LLM fine-tuning engineering** skills.
