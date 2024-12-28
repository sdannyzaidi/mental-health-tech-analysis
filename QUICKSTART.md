# Quick Start Guide

Get up and running with the Mental Health in Tech Analysis project in just a few minutes!

## 🚀 5-Minute Setup

### Prerequisites
- Python 3.7+ installed
- Git installed
- 2GB free disk space

### Step 1: Clone and Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/mental-health-tech-analysis.git
cd mental-health-tech-analysis

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Step 2: Launch Jupyter
```bash
jupyter notebook
```

### Step 3: Run Analysis
Open and run the notebooks in order:
1. `01_data_cleaning_and_eda.ipynb` - Data exploration
2. `02_machine_learning_analysis.ipynb` - ML analysis  
3. `03_statistical_inference.ipynb` - Statistical tests

## 📊 What You'll Find

### Key Insights
- **Mental Health Prevalence**: ~50% of tech workers have sought treatment
- **Company Size Matters**: Larger companies provide better support
- **Gender Differences**: Significant variations in openness levels
- **Stigma Exists**: Concerns about negative consequences persist

### Visualizations
- Demographic breakdowns
- Treatment patterns
- Company support analysis
- Statistical test results

### Machine Learning
- KNN classification model
- ~75% accuracy in predicting treatment-seeking
- Feature importance analysis

## 🎯 Quick Navigation

### For Researchers
- Start with `docs/methodology.md` for analytical approach
- Review `docs/data_dictionary.md` for variable details
- Check `docs/results_summary.md` for key findings

### For Practitioners
- Read the [Medium article](https://medium.com/@smdaniyalzaidi/mental-health-awareness-in-tech-companies-d81ceb9d7a15) for accessible insights
- Focus on recommendations in `docs/results_summary.md`
- Review company size analysis in notebooks

### For Developers
- Check `CONTRIBUTING.md` for contribution guidelines
- Review code in `notebooks/` directory
- See `requirements.txt` for dependencies

## 🔍 Key Files

| File | Purpose |
|------|---------|
| `README.md` | Complete project overview |
| `notebooks/01_*.ipynb` | Data cleaning and EDA |
| `notebooks/02_*.ipynb` | Machine learning analysis |
| `notebooks/03_*.ipynb` | Statistical inference |
| `docs/results_summary.md` | Key findings and recommendations |
| `data/raw/mental_health_survey_2014.csv` | Original survey data |

## ⚡ Common Issues

### Import Errors
```bash
# If you get import errors, ensure virtual environment is activated
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate     # Windows

# Then reinstall requirements
pip install -r requirements.txt
```

### Jupyter Not Starting
```bash
# Install jupyter explicitly
pip install jupyter

# Or use alternative
pip install jupyterlab
jupyter lab
```

### File Path Issues
- Ensure you're running notebooks from the project root directory
- Check that data files are in `data/raw/` directory
- Verify processed data is in `data/processed/`

## 📈 Next Steps

### Explore Further
1. **Modify Analysis**: Try different ML algorithms
2. **Add Visualizations**: Create new plots and charts
3. **Statistical Tests**: Explore additional hypotheses
4. **Documentation**: Improve or add documentation

### Contribute
1. **Fork Repository**: Create your own copy
2. **Make Changes**: Improve analysis or documentation
3. **Submit PR**: Share your improvements
4. **Get Recognition**: Be listed as a contributor

### Share Results
1. **Academic Use**: Cite the project in research
2. **Industry Application**: Apply insights in workplace
3. **Social Media**: Share interesting findings
4. **Blog Posts**: Write about your discoveries

## 🆘 Getting Help

### Documentation
- `README.md` - Complete project guide
- `docs/` - Detailed documentation
- `CONTRIBUTING.md` - Contribution guidelines

### Support
- **GitHub Issues**: Report bugs or ask questions
- **Discussions**: General questions and ideas
- **Email**: Contact maintainer for sensitive issues

### Resources
- [Medium Article](https://medium.com/@smdaniyalzaidi/mental-health-awareness-in-tech-companies-d81ceb9d7a15) - Accessible analysis
- [OSMI](https://osmihelp.org/) - Original data source
- [Mental Health Resources](https://www.mentalhealth.gov/) - Support information

## 🎉 Success!

You're now ready to explore mental health patterns in tech companies! 

**Remember**: This analysis aims to improve workplace mental health support. Use insights responsibly and consider the human impact of the data.

---

*Happy analyzing! 🧠💻*
