# ADA-Final-Project
# *Alcohol Intake and Glycated Hemoglobin (HbA1c) Among U.S Adults Without Diagnosed Diabetes, A Cross-Sectional Study Using NHANES 2017 to March 2020 (pre-pandemic Data)*
## *Project Description*
This repository contains codes used to examine the association between alcohol intake and HbA1c among U.S. adults using NHANES (pre-pandemic) data. The objectives of the project are to determine,
- association between alcohol consumption and HbA1c(%) (continuous)
- association between alcohol consumption and elevated HbA1c levels (categorical)
- whether sex modifies the association between alcohol consumption and HbA1c

## *Files Included*
- alcohol&hba1c.Rmd : R Markdown file with codes used to import, clean, summarize and analyze the data
- ada_fp_data.csv : Data used for this project
- README.md : This file

## *Data Source*
National Health and Nutrition Examination Survey (NHANES) 2017 to March 2020 (pre-pandemic) data downloaded from CDC NHANES website

## *What the Code Does*
- Loads the essential packages (haven, tidyverse, gtsummary, broom, car)
- Read the different NHANES files and merges them by SEQN
- Creates the exposure variable (alcohol intake) with 4 groups - Never, Former, Moderate, Heavy Drinkers based on the drinks consumed per week and sex)
- Creates the outcome variable, HbA1c % (contentious) and elevated HbA1c (>= 5.7%) (categorical)
- Recodes the covariates such as age, sex, race, education, income-to-poverty ratio, BMI, and smoking status
- creates a separate analysis data frame, excluding participants who are under 21 years, reported diagnosed diabetes, or have missing data
- The participants reduced from 15,560 to 5,437
- checks the distribution of HbA1c and the continuous covariants
- Creates a descriptive table of participants characteristics by alcohol group
- Runs linear regression, both unadjusted and adjusted models for continuous HbA1c
- Runs logistic regression, both unadjusted and adjusted models for elevated HbA1c, reports odds ratios, and model with squared terms for age and BMI
- Checks tether assumptions of linear and logistic regression
- Test effect modification by sex
- Plots the HbA1c by alcohol group
- Saves the merged data as a CSV file

## *How to Run the Code*
- Download or clone the repository to your computer
- Download the data and save them in the same folder as the Rmd file
- open alcohol&hba1c.Rmd in RStudio
- Make sure your working directory is set to the folder where the files are saved
- Run the script

# *Author*
- _NAME:_ *Sudharsan Ramamoorthy*
- _COURSE:_ *Advance Data Analysis (ADA)*
- _Date:_ *01 December 2026*

