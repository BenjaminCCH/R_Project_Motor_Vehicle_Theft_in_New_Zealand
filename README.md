# 📊 Motor Vehicle Theft Analysis (New Zealand, 2019–2023)

## 📌 Introduction
### 📝 Project Description
This project explores motor vehicle theft and related offences in New Zealand between 2019 and 2023. Using NZ Police offender demographic data, the analysis examines offender counts across different age groups and police districts, identifying key demographic and geographical patterns and trends over time. The findings provide insights into the distribution of these offences and potential areas for targeted crime prevention strategies.

### 📥 Report Files

The final analytical report is available to view here: [**Motor Vehicle Theft Analysis (HTML)**](https://benjamincch.github.io/R_Project_Motor_Vehicle_Theft_in_New_Zealand/Motor-Vehicle-Theft-in-New-Zealand.html)
The R Markdown script is available in the [**script folder**](./script/Motor%20Vehicle%20Theft%20in%20New%20Zealand.Rmd), together with the monthly datasets in the [**datasets folder**](./datasets/).

### 🚀 Steps to Run the Project

1. Clone or download this repository.
2. Open `Motor Vehicle Theft in New Zealand.Rmd` from the `script` folder in RStudio.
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

1. **Overall Offender Trends (2019–2023)**  
   Examined annual changes in total offender counts to identify overall trends in motor vehicle theft and related offences.
   ![Figure 1](images/figure_1.png)

2. **Offender Distribution by Age Group**  
   Compared offender counts across age groups to identify the most represented demographic groups.
   ![Figure 2](images/figure_2.png)

3. **Offender Trends by Age Group**  
   Analysed annual changes in offender counts across age groups to identify demographic trends over time.
   ![Figure 3](images/figure_3.png)

4. **Offender Distribution by Police District**  
   Compared offender counts across police districts to identify areas with the highest concentrations of offenders.
   ![Figure 4](images/figure_4.png)

5. **Offender Trends by Police District**  
   Examined annual changes in offender counts across police districts to identify regional patterns and variations over time.
   ![Figure 5](images/figure_5.png)

## 🎯 Conclusion

The analysis identified the 10–19 age group and Counties Manukau Police District as the most represented demographic group and geographic area, respectively, in motor vehicle theft and related offences between 2019 and 2023.

Overall, the findings revealed a decline in offender counts between 2019 and 2021, followed by an increase to a five-year high of 21,365 in 2023. These insights highlight key demographic and geographic patterns that may inform targeted youth prevention programmes, more effective policing strategies and community-based crime prevention initiatives.

