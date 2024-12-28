# Data Dictionary

## Dataset Overview

**Source**: Open Sourcing Mental Illness (OSMI) Mental Health in Tech Survey 2014  
**Size**: 1,259 responses  
**Format**: CSV  
**Collection Period**: 2014  

## Variable Descriptions

### Demographics

| Variable | Type | Description | Values/Range |
|----------|------|-------------|--------------|
| `Timestamp` | DateTime | Survey completion timestamp | Date/Time format |
| `Age` | Numeric | Respondent's age | 18-99 years |
| `Gender` | Categorical | Self-identified gender | Male, Female, Other variations |
| `Country` | Categorical | Country of residence | Various countries (US-dominated) |
| `state` | Categorical | US state/territory (if applicable) | US states and territories |

### Employment Information

| Variable | Type | Description | Values/Range |
|----------|------|-------------|--------------|
| `self_employed` | Binary | Self-employment status | Yes, No |
| `no_employees` | Categorical | Company size by employee count | 1-5, 6-25, 26-100, 100-500, 500-1000, More than 1000 |
| `remote_work` | Binary | Remote work arrangement (≥50% time) | Yes, No |
| `tech_company` | Binary | Whether employer is primarily tech-focused | Yes, No |

### Mental Health History & Treatment

| Variable | Type | Description | Values/Range |
|----------|------|-------------|--------------|
| `family_history` | Binary | Family history of mental illness | Yes, No |
| `treatment` | Binary | Has sought mental health treatment | Yes, No |
| `work_interfere` | Categorical | Mental health interference with work | Never, Rarely, Sometimes, Often |

### Company Mental Health Support

| Variable | Type | Description | Values/Range |
|----------|------|-------------|--------------|
| `benefits` | Categorical | Mental health benefits provided | Yes, No, Don't know |
| `care_options` | Categorical | Knowledge of mental health care options | Yes, No, Not sure |
| `wellness_program` | Categorical | Mental health in wellness programs | Yes, No, Don't know |
| `seek_help` | Categorical | Resources for learning about mental health | Yes, No, Don't know |
| `anonymity` | Categorical | Anonymity protection for treatment | Yes, No, Don't know |
| `leave` | Categorical | Ease of taking mental health leave | Very easy, Somewhat easy, Somewhat difficult, Very difficult, Don't know |

### Workplace Attitudes & Consequences

| Variable | Type | Description | Values/Range |
|----------|------|-------------|--------------|
| `mental_health_consequence` | Categorical | Perceived consequences of discussing mental health | Yes, No, Maybe |
| `phys_health_consequence` | Categorical | Perceived consequences of discussing physical health | Yes, No, Maybe |
| `coworkers` | Categorical | Willingness to discuss mental health with coworkers | Yes, No, Some of them |
| `supervisor` | Categorical | Willingness to discuss mental health with supervisor | Yes, No, Some of them |
| `mental_health_interview` | Categorical | Would bring up mental health in job interview | Yes, No, Maybe |
| `phys_health_interview` | Categorical | Would bring up physical health in job interview | Yes, No, Maybe |
| `mental_vs_physical` | Categorical | Company's equal treatment of mental vs physical health | Yes, No, Don't know |
| `obs_consequence` | Categorical | Observed negative consequences for others | Yes, No |

### Additional Information

| Variable | Type | Description | Values/Range |
|----------|------|-------------|--------------|
| `comments` | Text | Additional comments from respondents | Free text |

## Data Quality Notes

### Missing Values
- Some variables have "Don't know" or "Not sure" responses
- Missing values handled during preprocessing
- Text responses in `comments` field are sparse

### Data Cleaning Considerations
- Gender responses required standardization due to free-text input
- Age outliers were identified and handled
- Country names standardized for consistency
- Company size categories maintained as ordinal

### Derived Variables
During analysis, several derived variables were created:
- Binary mental health treatment indicator
- Company size groupings
- Geographic regions
- Mental health openness scores

## Survey Limitations

### Sampling Bias
- **Geographic**: Heavy US representation (>70%)
- **Gender**: Male-dominated responses (~75%)
- **Age**: Concentrated in 25-34 age range
- **Industry**: Tech-focused by design

### Temporal Considerations
- Data from 2014 may not reflect current workplace trends
- Mental health awareness has evolved significantly since collection
- Company policies and attitudes have likely changed

### Response Bias
- Self-reported data subject to social desirability bias
- Voluntary participation may skew toward those interested in mental health
- Workplace-based survey may discourage honest responses about employer

## Usage Recommendations

### For Analysis
- Consider demographic weights when generalizing findings
- Account for temporal limitations in interpretation
- Use appropriate statistical methods for categorical data
- Handle missing values consistently across analyses

### For Modeling
- Encode categorical variables appropriately
- Consider class imbalance in target variables
- Validate models on holdout sets
- Interpret results within context of survey limitations

## Data Ethics & Privacy

- All data is anonymized and publicly available
- No personally identifiable information included
- Aggregated reporting recommended for small subgroups
- Consider ethical implications when discussing sensitive topics

---

*This data dictionary serves as a comprehensive guide for understanding and working with the Mental Health in Tech Survey dataset. For questions or clarifications, please refer to the original OSMI documentation or contact the project maintainer.*
