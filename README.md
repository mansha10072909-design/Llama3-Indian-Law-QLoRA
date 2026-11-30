# Fine-Tuning Llama 3.1 8B on the Indian Law Dataset

## Project Overview
This project fine-tunes Meta Llama 3.1 8B Instruct for Indian-law question answering using QLoRA and PEFT.

## Technologies Used
- Python
- Hugging Face Transformers
- PEFT and LoRA
- BitsAndBytes (4-bit NF4 quantization)
- PyTorch
- Google Colab with NVIDIA Tesla T4 GPU

## Dataset
Hugging Face: `viber1/indian-law-dataset`

## Training Configuration
- Base model: Llama 3.1 8B Instruct
- Quantization: 4-bit NF4
- LoRA rank: 16
- LoRA alpha: 32
- Training samples: 2,000
- Validation samples: 300
- Epochs: 1

## Project Deliverables
- `Fine_Tuning_Llama_3_1_Indian_Law.ipynb` — complete implementation and experiment
- `Llama3_Indian_Law_QLoRA_Report.pdf` — final project report
- `evaluation_results.zip` — evaluation results and model comparisons

## Fine-Tuned Model Adapter

[Download the trained LoRA adapter (Google Drive)](https://drive.google.com/file/d/1mjDxUzPG3Z5DuxkCdVdiz8TMVdK388qj/view?usp=sharing)

## Results
The final training run completed one epoch in approximately 22.52 minutes on an NVIDIA Tesla T4 GPU.

- Training loss: approximately 1.15397
- Evaluation loss: 1.058144
- Peak GPU memory: 10.21 GB

## Disclaimer
This project is an educational prototype. Generated legal information must be verified against authoritative legal sources and should not be treated as legal advice.
