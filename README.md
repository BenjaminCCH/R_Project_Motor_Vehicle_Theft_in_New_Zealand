# 📊 Motor Vehicle Theft Analysis (New Zealand, 2019–2023)

## 📌 Introduction
### 📝 Project Description
This project explores motor vehicle theft and related offences in New Zealand between 2019 and 2023. Using NZ Police offender demographic data, the analysis examines offender counts across different age groups and police districts, identifying key demographic and geographical patterns and trends over time. The findings provide insights into the distribution of these offences and potential areas for targeted crime prevention strategies.

### 📥 Report Files

The final analytical report is available here: [**Motor Vehicle Theft Analysis (HTML)**](./Motor-Vehicle-Theft-in-New-Zealand.html).
The R Markdown script is available in the [**scripts folder**](./scripts/Motor%20Vehicle%20Theft%20in%20New%20Zealand.Rmd), together with the monthly datasets in the [**datasets folder**](./datasets/).

### 🚀 Steps to Run the Project

1. Clone or download this repository.
2. Open `Motor Vehicle Theft in New Zealand.Rmd` from the `scripts` folder in RStudio.
3. Ensure the monthly CSV datasets are available in the `datasets` folder.
4. Update the working directory or file paths in the script to match your local project directory.
5. Install the required R packages if they are not already installed.
6. Run the R Markdown script using **Knit** to generate the HTML report.

**Note:** Generating an HTML report does not require a LaTeX distribution. To generate a PDF report, a LaTeX distribution (e.g. TinyTeX) must be installed and configured.


### 🧰 Tools
- **Programming Language:** R
- **Reporting:** R Markdown
- **R Packages:** dplyr, purrr, tidyr, stringr, lubridate, ggplot2, knitr and kableExtra.

### 📂 Data Source

**Source:** [New Zealand Police – Unique Offenders (Demographics)](https://www.police.govt.nz/about-us/publications-statistics/data-and-statistics/policedatanz/unique-offenders-demographics)

The dataset contains offender demographic information and police district data for various offence categories in New Zealand. This project focuses on motor vehicle theft and related offences, analysing offender counts by age group and police district between 2019 and 2023.


## 🛠️ Skills Showcased

- **Data Import and Integration:** Imported and combined 60 monthly CSV files into a single dataset containing approximately 2.76 million observations.

- **Data Cleaning and Transformation:** Used dplyr and stringr to clean, filter, select, rename and standardise data for analysis.

- **Data Manipulation and Aggregation:** Applied lubridate to transform monthly dates into yearly intervals and aggregate offender counts across different time periods and categories.

- **Feature Engineering:** Combined individual age categories into broader age groups to facilitate demographic comparisons and improve analytical interpretability.

- **Exploratory Data Analysis (EDA):** Examined offender distributions and calculated counts and percentage distributions to identify demographic and geographical patterns.

- **Trend Analysis:** Investigated changes in offender counts between 2019 and 2023, including comparisons across different age groups and police districts.

- **Data Visualisation (ggplot2):** Developed bar charts and line charts to compare offender distributions, analyse yearly trends and communicate analytical findings.

- **Reproducible Analytical Reporting (R Markdown):** Integrated R code, data analysis, visualisations and written interpretations into a structured analytical report.

## 📈 Analysis Overview

### 🚗 1. Overall Offender Trends

Analysed annual changes in total offender counts associated with motor vehicle theft and related offences in New Zealand between 2019 and 2023.

### 👥 2. Offender Distribution by Age Group

Compared total offender counts and percentage distributions across different age groups to identify the demographic groups most commonly associated with these offences.

### 📉 3. Offender Trends by Age Group

Examined yearly changes in offender counts across different age groups to identify demographic trends and variations over the five-year period.

### 📍 4. Offender Distribution by Police District

Compared total offender counts across New Zealand police districts to identify geographic areas with higher concentrations of offenders.

### 📈 5. Offender Trends by Police District

Investigated yearly changes in offender counts across individual police districts to identify regional patterns and variations over time.

## 🎯 Conclusion

The analysis identified the 10–19 age group and Counties Manukau police district as the most represented demographic group and geographic area in motor vehicle theft and related offences between 2019 and 2023.

The findings also revealed a decline in offender counts between 2019 and 2021, followed by a noticeable increase through 2023. These insights highlight demographic and geographic patterns that may support targeted youth prevention programmes, improved policing strategies and community crime prevention initiatives.

