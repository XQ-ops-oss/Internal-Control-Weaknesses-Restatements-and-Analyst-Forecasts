# Internal Control Weaknesses, Restatements, and Analyst Forecasts

## Project Overview

Reliable financial statements are important to investors, creditors, analysts, and regulators. Strong internal controls help companies prevent and detect material misstatements, while weaknesses in these controls may reduce the reliability of reported financial information.

This project examines whether firms with material weaknesses in internal controls or financial statement restatements exhibit more earnings management, receive less accurate analyst forecasts, and experience different market reactions to earnings announcements. The project also evaluates whether historical financial and audit information can predict future restatements.

## Research Questions

The project addresses four research questions:

1. Do firms with material weaknesses or restatements engage in more earnings management?
2. Are analyst forecasts less accurate for these firms?
3. Do stock prices react differently to earnings surprises when firms have weak internal controls?
4. Can historical financial and audit information predict whether a firm will experience a future restatement?

## Data

The analysis covers US-listed firms from 2005 to 2023 using data obtained through WRDS from the following sources:

- **Compustat:** Financial statements, accruals, and firm-level control variables
- **Audit Analytics:** SOX 404 internal-control opinions and financial statement restatements
- **I/B/E/S:** Analyst forecasts and actual earnings
- **CRSP:** Daily stock returns used to calculate abnormal returns

The licensed underlying data are not included in this repository. This repository contains only project code and outputs.

## Methods

The project applies several empirical methods:

- A Modified Jones model and OLS regressions with year and industry fixed effects to examine earnings management
- Regression analysis of analyst forecast error, dispersion, bias, and coverage
- An event study measuring cumulative abnormal returns from three days before to five days after earnings announcements
- Logistic regression models using historical financial and audit information to predict future restatements
- Out-of-sample ROC curves and AUC to evaluate predictive performance

The prediction models were trained using observations from 2008 to 2017 and evaluated using subsequent out-of-sample observations.

## Main Findings

### 1. Earnings Management

Firm-years with material weaknesses have significantly higher absolute discretionary accruals after controlling for other firm characteristics. The mean absolute discretionary accrual is 0.313 for material-weakness firm-years, compared with 0.166 for other firm-years.

Approximately 28.6% of material-weakness firm-years are subsequently restated, compared with 8.8% of other firm-years. However, restatements are not statistically significant once material weaknesses are included in the model.

### 2. Analyst Forecasts

Price-scaled analyst forecast errors are approximately 3.4 times larger for firms with material weaknesses. The average forecast error is 1.94 for material-weakness firms, compared with 0.57 for firms without material weaknesses.

Analyst forecasts for material-weakness firms are also more optimistic. These relationships remain statistically significant after controlling for firm characteristics and including fixed effects. Restated firms, however, do not exhibit significantly larger forecast errors after the relevant controls are included.

### 3. Market Reaction

The stock market reacts more strongly to earnings news from firms with material weaknesses.

After controlling for other factors, material-weakness firms experience an additional negative reaction of approximately 0.54 percentage points when earnings miss expectations and an additional positive reaction of approximately 0.57 percentage points when earnings beat expectations.

These findings suggest that investors respond more strongly, rather than less strongly, to earnings surprises when firms have weak internal controls.

### 4. Predicting Future Restatements

The model predicting serious, or “Big R,” restatements achieves an out-of-sample AUC of 0.744, compared with 0.5 for a random prediction.

Important predictors of serious restatements include:

- Current internal-control weaknesses
- Multiple current weaknesses
- A prior restatement
- Receivables growth
- Leverage

Receivables growth and leverage are among the strongest predictors. Firms with one current material weakness have approximately 2.43 times greater odds of a future serious restatement, while firms with two or more weaknesses have approximately 2.88 times greater odds. A previous restatement increases the odds by approximately 2.11 times.

## Conclusion

The results indicate that weak internal controls are associated with greater earnings management, less accurate analyst forecasts, and stronger market reactions to earnings announcements.

Material-weakness disclosures appear to provide a better early-warning signal than financial statement restatements. Restatements are generally identified only after incorrect financial information has already been reported, whereas disclosures of internal-control weaknesses may help investors, analysts, auditors, and regulators identify high-risk firms earlier.

Historical restatements, internal-control weaknesses, receivables growth, and leverage can also contribute to predicting which firms are more likely to experience a future serious restatement.

## Data Availability

The underlying datasets from WRDS, Compustat, Audit Analytics, I/B/E/S, and CRSP are licensed and are therefore not redistributed through this public repository.
