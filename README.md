# 🔒 ML-Based Phishing URL Detection Model

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)](https://github.com/yourusername/phishing-detection)
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-orange.svg)](CONTRIBUTING.md)

A comprehensive machine learning system for detecting phishing URLs using various feature extraction techniques and multiple ML algorithms. This project provides both a Jupyter notebook for analysis and a Python script for real-time URL classification.

## 🌟 Features

- **Multi-Algorithm Approach**: Implements XGBoost, Random Forest, Decision Tree, and SVM
- **Comprehensive Feature Extraction**: 30+ URL-based features for robust detection
- **Real-time Classification**: Live URL analysis with detailed risk assessment
- **Web Scraping Capabilities**: Extracts domain information, SSL certificates, and more
- **User-friendly Interface**: Color-coded output for easy interpretation
- **Research Paper**: Includes detailed comparative analysis of ML models

## 📊 Dataset

The model is trained on a comprehensive dataset containing:
- **11,055 URLs** with 31 extracted features
- Balanced distribution of legitimate and phishing URLs
- Features include URL length, domain age, SSL status, and more

## 🚀 Quick Start

### Prerequisites

```bash
pip install -r requirements.txt
```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/RafiRiswan/URL-Based-Phishing-Detection.git
   cd URL-Based-Phishing-Detection
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the detection script**
   ```bash
   python extract_script.py
   ```

## 📁 Project Structure

```
├── ML-based-phishing-url-detection-model/
│   ├── PhishingDataset.csv          # Main dataset
│   ├── PhishingDataset.xlsx         # Excel version of dataset
│   ├── trained/                     # Trained model files
│   └── results_*.pkl               # Model results
├── extract_script.py               # Main detection script
├── ML-based-phishing-url-detection.ipynb  # Jupyter notebook
├── requirements.txt                # Python dependencies
└── Research_Paper_*.pdf           # Research documentation
```

## 🔧 Usage

### Using the Python Script

```python
from extract_script import main

# Analyze a single URL
url = "https://example.com"
result = main(url)
print(result)
```

### Using the Jupyter Notebook

1. Open `ML-based-phishing-url-detection.ipynb`
2. Run cells sequentially to:
   - Load and explore the dataset
   - Train multiple ML models
   - Compare model performance
   - Make predictions on new URLs

## 🎯 Feature Extraction

The system extracts 30+ features from URLs including:

| Feature Category | Examples |
|------------------|----------|
| **URL Structure** | Length, IP address presence, shortening services |
| **Domain Analysis** | Subdomain count, domain age, registration length |
| **Security Features** | SSL certificate, HTTPS tokens, port usage |
| **Content Analysis** | Favicon, iframe presence, popup windows |
| **Behavioral Patterns** | Redirects, email submission, abnormal URLs |

## 📈 Model Performance

The system implements multiple machine learning algorithms:

- **Stack Classifier**: Ensemble method combining multiple models for optimal performance
- **XGBoost**: High accuracy with gradient boosting
- **Random Forest**: Robust ensemble method
- **Decision Tree**: Interpretable classification
- **Support Vector Machine**: Effective for binary classification

## 🔬 Research

This project includes a comprehensive research paper: *"A Comparative Analysis of Machine Learning Models for URL-Based Phishing Detection"*

Key findings:
- Comparative analysis of multiple ML algorithms
- Feature importance analysis
- Performance metrics and evaluation
- Real-world applicability assessment

## 🛠️ Dependencies

- **regex**: Advanced regular expressions
- **requests**: HTTP library for web requests
- **tldextract**: URL parsing and domain extraction
- **beautifulsoup4**: HTML parsing and web scraping
- **python-whois**: Domain registration information
- **xgboost**: Gradient boosting framework
- **numpy**: Numerical computing
- **colorama**: Colored terminal output

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Dataset contributors and researchers
- Open-source community for libraries and tools
- Academic institutions for research support

## ⚠️ Disclaimer

This tool is for educational and research purposes. Always verify URLs through multiple sources and use additional security measures in production environments.

---

<div align="center">
  <p>Made with ❤️ for cybersecurity research</p>
  <p>⭐ Star this repository if you find it helpful!</p>
</div> 