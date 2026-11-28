---
id: "cursor-rules-tensorflow-deep-learning"
title: "Tensorflow Deep Learning 开发规范 (Cursor Rules)"
original_title: "tensorflow-deep-learning"
category: "cursor-rules"
subcategory: "移动端与游戏开发"
lang: "en"
tags: ["编码规范 (Cursor Rules)", "cursor-rules", "移动端与游戏开发", "Cursor Rules", "编码规范", "tensorflow", "deep", "learning", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/tensorflow-deep-learning.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Tensorflow Deep Learning 开发规范 (Cursor Rules)

## 适用场景

适用于 tensorflow / deep / learning 的 Cursor 工程规范提示词：TensorFlow and deep learning rules for building, training, evaluating, and deploying neural network models

## 提示词正文

```text
# TensorFlow and Deep Learning Rules

## Project Structure

- Separate data loading, model definition, training, evaluation, and serving code.
- Use `tf.data` pipelines for scalable input processing.
- Keep model hyperparameters in typed config files or dataclasses.
- Store checkpoints, logs, and exported models outside source directories.
- Keep notebooks exploratory; move repeatable training code into modules.

## Model Development

- Start with a small baseline model and a tiny overfit test before scaling.
- Use Keras layers and models unless lower-level TensorFlow APIs are required.
- Prefer explicit input shapes and named inputs/outputs.
- Use callbacks for checkpointing, early stopping, learning-rate scheduling, and TensorBoard logging.
- Use mixed precision only after validating numerical stability.
- Pin random seeds where reproducibility matters, while documenting nondeterministic GPU behavior.

## Training

- Validate data shapes, dtypes, label ranges, and class balance before training.
- Split data before augmentation or normalization fitting.
- Use validation data for tuning and a separate test set for final reporting.
- Track loss curves, metrics, learning rate, and resource use.
- Save the best checkpoint by validation metric, not by final epoch.

## Evaluation

- Report task-appropriate metrics such as AUROC, F1, calibration, perplexity, BLEU/ROUGE, or MAE/RMSE.
- Include confusion matrices or error slices for classification tasks.
- Evaluate on edge cases and distribution shifts when data allows.
- Compare against non-neural baselines when the dataset is small or tabular.

## Deployment

- Export models with clear input signatures.
- Keep preprocessing consistent between training and serving.
- Add smoke tests that load the exported model and run inference on sample inputs.
- Monitor latency, memory, prediction drift, and input schema changes.

## Common Mistakes

- Do not tune architecture before verifying labels and data quality.
- Do not leak validation data through preprocessing or augmentation.
- Do not rely on accuracy alone for imbalanced data.
- Do not deploy a notebook-only model.
- Do not ignore batch size, dtype, and device differences between training and inference.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`cursor-rules` / 移动端与游戏开发 · 正文语言：`en`
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/tensorflow-deep-learning.mdc) · 开源协议：`CC0-1.0`
