# Mental Health Awareness in Tech Companies

Data analysis of the **OSMI Mental Health in Tech Survey (2014)**, looking at mental health awareness, workplace support, and employees' attitudes toward seeking treatment.

[Medium Article](https://medium.com/@smdaniyalzaidi/mental-health-awareness-in-tech-companies-d81ceb9d7a15)

## What I Looked At

The analysis focuses on questions such as:

* How open are employees about mental health at work?
* What factors affect whether employees seek treatment?
* How do companies support employees with mental health issues?
* Does workplace culture influence these attitudes?

## Dataset

The dataset comes from [Open Sourcing Mental Illness (OSMI)](https://osmihelp.org/research).

* **1,259 responses**
* **2014 survey**
* **27 variables**
* Responses from employees in the tech industry

The dataset is heavily weighted toward US respondents, so the results should be interpreted with that limitation in mind.

## Analysis

The project covers:

* Data cleaning and preprocessing
* Exploratory data analysis
* Statistical hypothesis testing
* K-Nearest Neighbors (KNN) classification

The notebooks contain the analysis and visualizations.

## Project Structure

```text
mental-health-tech-analysis/
├── README.md
├── requirements.txt
├── data/
├── notebooks/
│   ├── DataCleaningAndEDA.ipynb
│   ├── KNN.ipynb
│   └── Statistical Inference.ipynb
├── docs/
└── results/
```

## Running the Project

Clone the repository:

```bash
git clone https://github.com/yourusername/mental-health-tech-analysis.git
cd mental-health-tech-analysis
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Then open the notebooks in the `notebooks/` directory.

## Key Takeaways

The analysis looks at the relationship between workplace culture, company support, and attitudes toward mental health treatment. It also highlights demographic and sampling biases in the dataset.

Because the data is from **2014**, the findings may not represent the current state of the tech industry.

## License

MIT License.

## Author

**Daniyal Zaidi**

[Medium](https://medium.com/@smdaniyalzaidi)
