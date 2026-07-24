# 📚 Fine-tuning Gemma 3 Vision (4B) for Persian Book Title Recognition

> Fine-tuning Google's **Gemma 3 Vision (4B)** model using **Unsloth** for recognizing Persian book titles directly from book cover images.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![Gemma3](https://img.shields.io/badge/Gemma%203-Vision%204B-green)
![Unsloth](https://img.shields.io/badge/Unsloth-PEFT-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Project Overview

This project demonstrates parameter-efficient fine-tuning of **Gemma 3 Vision (4B)** using the **Unsloth** framework.

The objective is to adapt a pretrained Vision Language Model (VLM) to accurately recognize **Persian book titles** from book cover images.

Unlike traditional OCR systems, this approach leverages a multimodal large language model capable of understanding both visual and textual information.

---

## Features

- Fine-tuning Gemma 3 Vision (4B)
- PEFT (LoRA)
- Unsloth optimized training
- Persian Book Title Recognition
- Automatic Evaluation
- Metric Comparison

---

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Unsloth
- PEFT (LoRA)
- Gemma 3 Vision (4B)
- Google Colab

---


## Dataset

The model was fine-tuned on the public Hugging Face dataset:

🔗 <Link url="https://huggingface.co/datasets/shenasa/bookroom-persian-book-covers-and-titles" title="shenasa/bookroom-persian-book-covers-and-titles"/>

The dataset contains Persian book cover images paired with their corresponding titles and metadata, making it suitable for training and evaluating vision-language models on Persian book title recognition tasks.

---

## Evaluation

The fine-tuned model was evaluated against the original pretrained Gemma 3 Vision model.

| Metric | Base Model | Fine-tuned |
|---------|-----------:|-----------:|
| Levenshtein Accuracy | 0.04 | **0.63** |
| Word-level F1 | 0.03 | **0.55** |
| Exact Match | 0.00 | **0.20** |

### Metric Comparison

![Comparison](images/metric_comparison.png)

### Summary

The fine-tuned model substantially outperformed the original pretrained model across all evaluation metrics.

- **Levenshtein Accuracy** improved from **0.04** to **0.63**.
- **Word-level F1** increased from **0.03** to **0.55**.
- **Exact Match** improved from **0.00** to **0.20**.

These results demonstrate that parameter-efficient fine-tuning significantly enhances the model's ability to recognize Persian book titles.

---

## Repository Structure

```
.
├── notebook
├── images
├── outputs
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Future Work

- Larger Persian datasets
- Full Persian OCR
- Document OCR
- Hugging Face model release
- Gradio Demo

---

## License

MIT License

---

⭐ If you find this project useful, consider giving it a star.