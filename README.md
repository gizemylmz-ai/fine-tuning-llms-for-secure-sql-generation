# Fine-Tuning LLMs for Secure SQL Generation

A comprehensive framework for fine-tuning Large Language Models (LLMs) on the Spider dataset for Text-to-SQL generation using LoRA (Low-Rank Adaptation) and 4-bit quantization.

## 📋 Project Overview

This project implements efficient fine-tuning of multiple state-of-the-art LLMs for converting natural language questions into SQL queries. The framework leverages:

- **LoRA (Low-Rank Adaptation)**: Parameter-efficient fine-tuning technique
- **4-bit Quantization**: Memory-efficient model loading using BitsAndBytes
- **Unsloth**: Accelerated training and inference library
- **Spider Dataset**: Large-scale cross-domain Text-to-SQL benchmark

## 🏗️ Project Structure

```
fine-tuning-llms-for-secure-sql-generation/
├── notebooks/
│   ├── Training_FT_LoRA.ipynb    # Training notebook for fine-tuning models
│   ├── Inference_FT_LoRA.ipynb   # Inference notebook for generating SQL
│   └── requirements.txt          # Python dependencies
├── results/
│   ├── mistral-7b-instruct-v0.3-bnb-4bit/
│   ├── codellama-7b-bnb-4bit/
│   ├── codellama-13b-bnb-4bit/
│   ├── Qwen2.5-Coder-7B-Instruct-bnb-4bit/
│   └── Qwen2.5-Coder-14B-Instruct-bnb-4bit/
├── Efficient Fine-Tuning of Large Language Models for Text-to-SQL Generation.pdf
└── README.md
```

## 🤖 Models

The following models are fine-tuned and evaluated:

| Model | Parameters | Quantization |
|-------|------------|--------------|
| Mistral-7B-Instruct-v0.3 | 7B | 4-bit |
| CodeLlama-7B-Instruct | 7B | 4-bit |
| CodeLlama-13B-Instruct | 13B | 4-bit |
| Qwen2.5-Coder-7B-Instruct | 7B | 4-bit |
| Qwen2.5-Coder-14B-Instruct | 14B | 4-bit |

🔗 **Fine-tuned models available on HuggingFace**: [gizemylmz/fine-tuning-llms-for-secure-sql-generation](https://huggingface.co/collections/gizemylmz/fine-tuning-llms-for-secure-sql-generation)

## 📊 Results Structure

Each model directory under `results/` contains:
- `base/` - Results from base (pre-trained) model
- `r16/` - Results from LoRA fine-tuned model (rank=16)
- `r32/` - Results from LoRA fine-tuned model (rank=32)

Each subdirectory contains:
- `*_test_gold.txt` - Ground truth SQL queries
- `*_test_pred.txt` - Model predictions
- `*_test_pred_fixed.txt` - Post-processed predictions

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- CUDA-compatible GPU (recommended: 16GB+ VRAM)
- Google Colab (recommended for easy setup)

### Installation

```bash
pip install unsloth
pip install --upgrade --no-deps "unsloth[colab-new] @ git+https://github.com/unslothai/unsloth.git"
pip install sqlparse huggingface_hub
```

### Training

1. Open `notebooks/Training_FT_LoRA.ipynb` in Google Colab
2. Mount your Google Drive
3. Configure paths to Spider dataset
4. Select model and LoRA configuration (rank 16 or 32)
5. Run all cells to fine-tune the model

### Inference

1. Open `notebooks/Inference_FT_LoRA.ipynb` in Google Colab
2. Mount your Google Drive
3. Load your fine-tuned model from HuggingFace Hub or local path
4. Run inference on the Spider dev set

## 📖 Dataset: Spider

Spider is a large-scale, complex, and cross-domain semantic parsing and Text-to-SQL dataset.

| Attribute | Value |
|-----------|-------|
| **Version** | 1.0 (Updated 08/03/2020) |
| **Training Examples** | 7,000 (Spider) + 1,659 (other sources) |
| **Development Examples** | 1,034 |
| **Databases** | 166 unique schemas |
| **Source** | EMNLP 2018 |

**Evaluation Benchmark**: Spider Exact Match (EM) and Execution Accuracy (EX)

### Downloading Spider Dataset

```bash
# Download from official source
wget https://drive.usercontent.google.com/download?id=1iRDVHLr4mX2wQKSgA9J8Pire73Jahh0m -O spider.zip

# Extract the dataset
unzip spider.zip -d spider/
```

Alternatively, download directly from [Google Drive](https://drive.google.com/uc?export=download&id=1iRDVHLr4mX2wQKSgA9J8Pire73Jahh0m) or the [official Spider website](https://yale-lily.github.io/spider).

After extraction, the `spider/` folder should contain:
- `train_spider.json` - Main training data (7,000 examples)
- `train_others.json` - Additional training data (1,659 examples)
- `dev.json` - Development set (1,034 examples)
- `tables.json` - Database schema definitions
- `database/` - SQLite database files

For more information, see the [Spider paper](https://arxiv.org/abs/1809.08887) and [official leaderboard](https://yale-lily.github.io/spider).

## 🔧 Configuration

Key training hyperparameters:
- **Max Sequence Length**: 1024 tokens
- **LoRA Rank**: 16 or 32
- **LoRA Alpha**: 16 or 32
- **LoRA Dropout**: 0
- **Target Modules**: q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj

## 📝 Citation

If you use this work, please cite the Spider dataset:

```bibtex
@inproceedings{Yu&al.18c,
  year = 2018,
  title = {Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL Task},
  booktitle = {EMNLP},
  author = {Tao Yu and Rui Zhang and Kai Yang and Michihiro Yasunaga and Dongxu Wang and Zifan Li and James Ma and Irene Li and Qingning Yao and Shanelle Roman and Zilin Zhang and Dragomir Radev}
}
```

## 📄 License

This project is for educational and research purposes as part of CMPE 586 Term Project.

## 👥 Authors

CMPE 586 Term Project Team
