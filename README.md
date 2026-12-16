# 22AIE463 — Time Series Analysis

**B.Tech CSE (AI), Semester VI · Even Semester 2026–27 · Sections A & B**

Amrita School of Artificial Intelligence, Amrita Vishwa Vidyapeetham, Coimbatore

**Instructor:** Dr. Vipin Venugopal, Assistant Professor (Selection Grade)

| L-T-P-C | Curriculum |
|:---:|:---:|
| 2-0-3-3 | BTC-AIE B.Tech Curriculum, June 2022 |

---

## About the course

This course covers the tools and techniques needed to analyse time series data. It starts with the statistical foundations of linear time series models, moves on to volatility, nonlinear and state-space models, and ends with machine learning and deep learning methods for predictive analytics. Throughout, the emphasis is on building models from both stationary and non-stationary data.

## Course outcomes

After completing this course, students will be able to:

| CO | Outcome |
|:---:|---|
| **CO1** | Analyse linear time series data |
| **CO2** | Analyse nonlinear time series data |
| **CO3** | Analyse stationary and non-stationary time series data |
| **CO4** | Apply ML/DL models to perform predictive analytics on time series data |

## Syllabus

### Unit 1 — Foundations and linear models
Introduction · Review of basic statistics · Stationarity · Ergodicity · Autocorrelation · Partial autocorrelation · Linear models · Autoregressive (AR) models · Moving average (MA) models

### Unit 2 — ARIMA family and volatility models
ARMA · ARIMA · SARIMA · Vector autoregression (VAR) · Conditional heteroscedastic models · ARCH · GARCH

### Unit 3 — Nonlinear and state-space models
Nonlinear models · Tests for stationarity · Tests for nonlinearity · State-space models

### Unit 4 — Learning-based models
Machine learning models · Deep learning models · Precursors for catastrophic transitions

## Lectures and labs

| # | Topic | Slides | Notes | Lab |
|:---:|---|:---:|:---:|---|
| 1 | Introduction | [PDF](Lecture%20Notes/Lecture1_Introduction.pdf) | [PDF](Lecture%20Notes/Lecture1_Notes.pdf) | [Lab 1: Getting to Know Time Series](Labs/Lab1_Getting_to_Know_Time_Series_student.ipynb) |
| 2 | Stationarity | [PDF](Lecture%20Notes/Lecture2_Stationarity.pdf) | [PDF](Lecture%20Notes/Lecture2_Notes.pdf) | [Lab 2: Mean, Autocovariance and Stationarity](Labs/Lab2_Mean_Autocovariance_Stationarity_student.ipynb) |
| 3 | Basic Models | [PDF](Lecture%20Notes/Lecture3_TimeSeriesModels.pdf) | [PDF](Lecture%20Notes/Lecture3_Notes.pdf) | [Lab 3: Decomposition, Basic Models, ACF and PACF](Labs/Lab3_Decomposition_Models_ACF_PACF_student.ipynb) |

New lectures and labs are added as the course progresses. Check back before each class.

## Repository structure

```
22AIE463---Time-Series-Analysis/
├── Lecture Notes/   # Slides (LectureN_<Topic>.pdf) and notes (LectureN_Notes.pdf)
├── Labs/            # Lab notebooks (LabN_<Topic>_student.ipynb)
│   └── data/        # Datasets used in the labs
└── README.md
```

## Text books and references

**Course reference book:** W. W. S. Wei, *Time Series Analysis: Univariate and Multivariate Methods*, 2nd ed. (Classic Version), Pearson.

**Syllabus text books and references**

1. J. D. Cryer and K.-S. Chan, *Time Series Analysis: With Applications in R*, 2nd ed., Springer, 2008.
2. R. H. Shumway and D. S. Stoffer, *Time Series Analysis and Its Applications: With R Examples*, 3rd ed., Springer, 2011.
3. G. E. P. Box, G. M. Jenkins, G. C. Reinsel and G. M. Ljung, *Time Series Analysis: Forecasting and Control*, 5th ed., Wiley, 2016.
4. A. Nielsen, *Practical Time Series Analysis: Prediction with Statistics and Machine Learning*, O'Reilly, 2019.

## Evaluation pattern

| Assessment | Internal / External | Weightage (%) |
|---|:---:|:---:|
| Assignments (minimum 2) | Internal | 20 |
| Quizzes (minimum 2) | Internal | 20 |
| Term project | Internal | 30 |
| End-semester examination | External | 30 |

## Getting started

The lab component uses Python. You can run the lab notebooks in [Google Colab](https://colab.research.google.com/) or on your own machine:

```bash
git clone https://github.com/VipinBioLab/22AIE463---Time-Series-Analysis.git
cd 22AIE463---Time-Series-Analysis
pip install numpy pandas matplotlib scipy statsmodels arch scikit-learn torch jupyter
jupyter notebook Labs/
```

Labs 1–3 need only `numpy`, `pandas`, `matplotlib` and `statsmodels`. The other packages are used later in the course:

- `statsmodels`: ACF/PACF, decomposition, AR/MA/ARIMA/SARIMA, VAR, stationarity tests (ADF, KPSS), state-space models
- `arch`: ARCH/GARCH volatility models
- `scikit-learn`, `torch`: machine learning and deep learning forecasters

## Contact

For questions about the course, write to [v_vipin@cb.amrita.edu](mailto:v_vipin@cb.amrita.edu) or meet me during office hours.

---

<sub>Course material is for students of 22AIE463 at Amrita Vishwa Vidyapeetham. Syllabus as per the BTC-AIE B.Tech Curriculum (June 2022).</sub>
