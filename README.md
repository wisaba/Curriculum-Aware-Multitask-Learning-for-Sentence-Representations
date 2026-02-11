# Curriculum-Aware-Multitask-Learning-for-Sentence-Representations
The model is trained simultaneously on heterogeneous tasks:

Semantic Textual Similarity (STS-B): Fine-grained regression.

Sentiment Analysis (SST-2): Single-sentence classification.

Paraphrase Identification (QQP): Sentence-pair classificat


Key Features & Innovations

1. Mean Pooling StrategyMoving beyond the standard [CLS] token, this project implements Mean Pooling over the final hidden states of BERT. This ensures that the sentence embedding captures the global context of all tokens, leading to more stable and isotropic representation geometry.


2. Task-Aware SamplingTo mitigate dataset imbalance (e.g., the massive size of QQP vs. the small STS-B), we implement a probabilistic sampler. At each optimization step, a task is sampled from a categorical distribution $P(\text{task})$, ensuring that smaller datasets provide sufficient gradient signal without being "washed out."


3. Curriculum-Aware SchedulingWe adapt the sampling probabilities ($\alpha, \beta, \gamma$) dynamically during training:Early Phase: Focus on high-resource, structure-heavy tasks (QQP/NLI) to establish a stable embedding space.Late Phase: Shift focus toward fine-grained semantic tasks (STS-B) to "polish" the representation for similarity calibration.


4. Pearson Correlation Coefficient (PCC) LossFor the STS-B task, we transition from standard MSE to a PCC-based loss function. This directly optimizes the model for the evaluation metric, encouraging the model to maintain a consistent linear correlation between predicted and ground-truth similarity scores.


🛠 Methodology & Model Architecture
The architecture consists of a Shared BERT Encoder with task-specific heads.Encoder: bert-base-uncasedHeads: Linear layers for classification (SST, QQP) and a regression head for similarity (STS).Optimization: Simultaneous multitask updates using the dynamic scheduler.

📚 References & Inspiration

The core ideas of this project are inspired by and build upon the following seminal works:

Sentence-BERT (Reimers & Gurevych, 2019): For the Mean Pooling and Siamese structure foundations.

BERT (Devlin et al., 2019): For the base transformer architecture.

Curriculum Learning (Bengio et al., 2009): The inspiration for the dynamic task scheduling strategy.

SimCSE (Gao et al., 2021): For insights into sentence embedding geometry.

GLUE Benchmark (Wang et al., 2018): For standardized task evaluation.
