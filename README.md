# Bengali Dialect Identification using NLP

## 📋 Project Overview
This research presents a deep learning-based approach to classify Bengali dialects using Transformer architectures, specifically **BanglaBERT**, **Multilingual BERT**, and **XLM-RoBERTa**. The model achieves **95.9% accuracy** in identifying regional dialects from transcribed Bengali speech data.

## 🎯 Key Features
- **Multi-dialect Classification**: Identifies 10 Bengali regional dialects  
- **State-of-the-art Models**: Implements BanglaBERT, mBERT, and XLM-RoBERTa  
- **High Accuracy**: Achieves 95.9% test accuracy with BanglaBERT  
- **Comprehensive Evaluation**: Includes precision, recall, F1-score, and confusion matrix analysis  

## 📊 Dataset
- **Source**: Transcribed Bengali speech from 10 dialectal regions  
- **Preprocessing**: Text normalization, tokenization, label encoding  
- **Split**: 80% training, 10% validation, 10% testing  

## 🏗️ Model Architecture
### Transformer Models Used:
1. **BanglaBERT** - Bengali-specific BERT model  
2. **Multilingual BERT** - Supports 100+ languages  
3. **XLM-RoBERTa** - Cross-lingual optimization  

### Training Configuration:
- **Optimizer**: AdamW  
- **Learning Rate**: 2 × 10⁻⁵  
- **Batch Size**: 16  
- **Epochs**: 10  
- **Loss Function**: Cross-Entropy Loss  

## 📈 Results
| Model              | Training Accuracy | Validation Accuracy | Test Accuracy |
|--------------------|------------------|-------------------|---------------|
| **BanglaBERT**     | 96.3%            | 95.4%             | **95.9%**     |
| XLM-RoBERTa        | 94.5%            | 93.3%             | 93.8%         |
| Multilingual BERT  | 93.8%            | 92.1%             | 92.5%         |

## 📁 Project Structure
bengali-dialect-identification/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── splits/
│
├── models/
│   ├── banglaBERT/
│   ├── mBERT/
│   └── xlm-roberta/
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── preprocessing.ipynb
│   └── training.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   ├── evaluate.py
│   └── utils.py
│
├── results/
│   ├── figures/
│   ├── model_checkpoints/
│   └── metrics.json
│
├── requirements.txt
├── LICENSE
└── README.md

## 🚀 Installation & Usage

### Prerequisites
```bash
Python 3.8+
PyTorch 1.9+
Transformers 4.20+
📊 Visualization
- Confusion Matrix: Model performance across different dialects
- Accuracy Comparison: Bar charts comparing model performances
- Training Curves: Loss and accuracy over epochs
🎯 Applications
- Speech Recognition: Improve accuracy for regional accents
- Machine Translation: Dialect-aware translation systems
- Sentiment Analysis: Regional sentiment understanding
- Customer Service: Automated dialect-aware chatbots
🔮 Future Work
- [ ] Expand dataset with more dialects
- [ ] Integrate phonetic embeddings
- [ ] Develop hybrid CNN-Transformer models
- [ ] Real-time speech-to-text dialect recognition
- [ ] Web-based dialect identification tool
👥 Contributors
- Alimul Islam Eram Khan - alimulislam.cse.20210104110@aust.edu
- Sharjil Shabab Khan - shariil.cse.20210104108@aust.edu
- Md. Shaleh Abu Mayeen - shaleh.cse.20210104123@aust.edu
- Md. Fahim Shakil Chowdhury - fahim.cse.20210104128@aust.edu
Affiliation: Department of Computer Science and Engineering, Ahsanullah University of Science and Technology (AUST), Dhaka-1208, Bangladesh
📚 Citation
If you use this code or findings in your research, please cite:
@article{bengali_dialect_2024,
  title={Bengali Dialect Identification using Transformer-based NLP Models},
  author={Khan, Sharjil Shabab and Khan, Alimul Islam Eram and Mayeen, Md. Shaleh Abu and Chowdhury, Md. Fahim Shakil},
  journal={GitHub Repository},
  year={2024},
  url={https://github.com/yourusername/bengali-dialect-identification}
}


📄 License
This project is licensed under the MIT License - see the [Looks like the result wasn't safe to show. Let's switch things up and try something else!] file for details.
🙏 Acknowledgments
- Hugging Face for transformer models
- Bengali NLP research community
- AUST Department of CSE

⭐ Star this repo if you find it useful! ⭐

Note: This project is part of academic research at Ahsanullah University of Science and Technology (AUST). For any queries, please contact the contributors via email.

Now you can copy this entire block straight into your GitHub repo as `README.md`. Would you like me to also polish it with badges (like build status, license, stars) so it looks more professional on GitHub?


@article{bengali_dialect_2024,
  title={Bengali Dialect Identification using Transformer-based NLP Models},
  author={Khan, Sharjil Shabab and Khan, Alimul Islam Eram and Mayeen, Md. Shaleh Abu and Chowdhury, Md. Fahim Shakil},
  journal={GitHub Repository},
  year={2024},
  url={https://github.com/yourusername/bengali-dialect-identification}
}
