# Mental Health Awareness in Tech Companies

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

A comprehensive data analysis project examining mental health awareness, support systems, and workplace culture in technology companies. This study analyzes survey data from tech employees to understand the prevalence of mental health issues and organizational responses.

## 📖 Medium Article

Read the detailed analysis and insights in my Medium article: [Mental Health Awareness in Tech Companies](https://medium.com/@smdaniyalzaidi/mental-health-awareness-in-tech-companies-d81ceb9d7a15)

## 🎯 Project Overview

The tech industry has experienced tremendous growth over the past decade, making it a dream workplace for many. However, the competitive and fast-paced environment comes with its own challenges. This project analyzes the prevalence of mental health issues among tech employees and examines how both companies and employees respond to these challenges.

### Research Questions

- How does the nature of work affect the way employees face and respond to mental health issues?
- Does poor mental health affect productivity in tech companies?
- How open are tech employees about their mental health in their workplace?
- What factors influence employees' willingness to discuss mental health?
- Do companies differentiate between mental and physical health treatment?
- How do tech companies accommodate employees with mental health issues?

## 📊 Dataset

The dataset, titled "Mental Health in Tech Survey," is obtained from [Open Sourcing Mental Illness (OSMI)](https://osmihelp.org/research). It contains survey responses from 2014, representing one of the first comprehensive studies targeting mental health in tech companies.

**Dataset Features:**
- **Size**: 1,259 responses from tech industry employees
- **Year**: 2014 (baseline study)
- **Scope**: Global survey with focus on workplace mental health
- **Variables**: 27 features covering demographics, work environment, and mental health attitudes

## 🔬 Methodology

### 1. Data Cleaning & Preprocessing
- Handled missing values and inconsistent entries
- Standardized categorical variables
- Created derived features for analysis

### 2. Exploratory Data Analysis (EDA)
- Demographic analysis and distribution patterns
- Correlation analysis between variables
- Visualization of key trends and patterns

### 3. Machine Learning Analysis
- **K-Nearest Neighbors (KNN) Classification**
- Predictive modeling for mental health treatment seeking behavior
- Feature importance analysis

### 4. Statistical Inference
- Hypothesis testing for key research questions
- Statistical significance testing
- Confidence interval analysis

## 📈 Key Findings

### Demographics & Bias Analysis
- **Geographic Bias**: Dominated by US-based responses
- **Gender Imbalance**: Significant male-to-female ratio disparity
- **Age Distribution**: Peak responses from 25-34 age group (career adjustment period)

### Workplace Mental Health Insights
- Limited correlation between actual work factors and mental health outcomes
- Significant impact of organizational culture and support systems
- Differences in treatment of mental vs. physical health issues
- Varying levels of openness based on company size and culture

### Organizational Factors
- Company size influences mental health support availability
- Remote work policies impact employee mental health discussions
- Anonymity concerns affect help-seeking behavior

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook
- Git

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/mental-health-tech-analysis.git
   cd mental-health-tech-analysis
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## 📁 Project Structure

```
mental-health-tech-analysis/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│   ├── raw/                    # Original datasets
│   │   ├── Tech.csv           # Main survey data
│   │   ├── Cols.csv           # Column descriptions
│   │   └── Cleaned Data/      # Preprocessed data
│   └── processed/             # Analysis-ready datasets
├── notebooks/                 # Jupyter notebooks
│   ├── DataCleaningAndEDA.ipynb
│   ├── KNN.ipynb
│   └── Statistical Inference.ipynb
├── src/                       # Source code modules
├── docs/                      # Documentation
│   ├── data_dictionary.md
│   ├── methodology.md
│   └── Overview.pdf
└── results/                   # Analysis outputs
    ├── figures/               # Generated plots and charts
    └── presentations/         # Final presentation materials
```

## 🚀 Usage

### Running the Analysis

1. **Data Cleaning and EDA**
   ```bash
   jupyter notebook notebooks/DataCleaningAndEDA.ipynb
   ```

2. **Machine Learning Analysis**
   ```bash
   jupyter notebook notebooks/KNN.ipynb
   ```

3. **Statistical Testing**
   ```bash
   jupyter notebook notebooks/Statistical\ Inference.ipynb
   ```

### Key Notebooks

- **`DataCleaningAndEDA.ipynb`**: Comprehensive data cleaning, preprocessing, and exploratory analysis
- **`KNN.ipynb`**: K-Nearest Neighbors classification for predicting treatment-seeking behavior
- **`Statistical Inference.ipynb`**: Hypothesis testing and statistical analysis

## 📊 Results & Visualizations

The analysis reveals several important insights about mental health in tech companies:

1. **Organizational Culture Impact**: Company culture and support systems have more influence on mental health outcomes than specific work factors
2. **Demographic Patterns**: Significant variations in mental health awareness and treatment across different demographic groups
3. **Support System Gaps**: Identified areas where companies can improve mental health support

## 🔍 Limitations & Future Work

### Current Limitations
- **Temporal Scope**: Data from 2014 may not reflect current industry trends
- **Geographic Bias**: Overrepresentation of US-based responses
- **Sample Bias**: Uneven demographic distribution
- **Missing Variables**: Lack of direct stress and anxiety measurements

### Future Research Directions
- Longitudinal analysis comparing trends over multiple years
- Expanded demographic representation
- Integration of additional mental health indicators
- Cross-industry comparative analysis

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📚 Citation

If you use this work in your research, please cite:

```bibtex
@misc{zaidi2024mentalhealth,
  title={Mental Health Awareness in Tech Companies: A Data Analysis Study},
  author={Daniyal Zaidi},
  year={2024},
  url={https://github.com/yourusername/mental-health-tech-analysis}
}
```

## 🙏 Acknowledgments

- [Open Sourcing Mental Illness (OSMI)](https://osmihelp.org/) for providing the dataset
- The tech community for participating in mental health awareness initiatives
- Contributors and reviewers who helped improve this analysis

## 📞 Contact

- **Author**: Daniyal Zaidi
- **Medium**: [@smdaniyalzaidi](https://medium.com/@smdaniyalzaidi)
- **Article**: [Mental Health Awareness in Tech Companies](https://medium.com/@smdaniyalzaidi/mental-health-awareness-in-tech-companies-d81ceb9d7a15)

---

*This project aims to contribute to the important conversation about mental health in the workplace and provide data-driven insights for improving support systems in tech companies.*
