# STAT184-F26-Assign4.3-XiruiChen

## Introduction

This repository contains my STAT 184 Assignment 4.3 project. The goal of this project is to organize and document my previous analysis of COVID-19 mortality rates by vaccination status and age group.

The analysis uses a dataset with 268,166 individual records and three variables: age group, vaccination status, and COVID-19 outcome. I use this data to compare mortality rates between vaccinated and unvaccinated individuals and to examine differences across age groups.

The repository includes the Quarto analysis document and metadata describing the data folder. The dataset is stored locally and excluded from GitHub using `.gitignore`.


## Implementation

The analysis was completed using R and Quarto. I used `read.csv()` to load the COVID-19 dataset and packages such as `dplyr` and `tidyr` to organize and summarize the data.

I used `ggplot2` to create visualizations comparing mortality rates across vaccination statuses and age groups. I also used `knitr` to format tables and `scales` to display percentages clearly.

One challenge was managing the dataset while keeping the repository organized. I addressed this by storing the CSV file in the local `data` folder, adding it to `.gitignore` to prevent uploading the raw data to GitHub, and creating a metadata file to describe the dataset.


## Results and Conclusion

The analysis showed that COVID-19 mortality rates differed across vaccination statuses and age groups. Overall, the observed mortality rate was 0.41% among vaccinated individuals and 0.17% among unvaccinated individuals.

However, when the data was separated by age group, vaccinated individuals had lower observed mortality rates in both age groups. Among individuals aged 50 and older, the mortality rate was 1.68% for vaccinated individuals compared with 5.96% for unvaccinated individuals. Mortality rates were much lower among individuals under 50.

These results show why age is important when comparing mortality rates. The overall comparison can be affected by differences in the age distribution of the groups. Since this is an observational analysis, the results show associations and do not prove that vaccination caused a particular outcome.

<img width="1664" height="1016" alt="9626299C-69B1-4354-85AE-6E9AFEB9D0CC" src="https://github.com/user-attachments/assets/d929c24a-f551-4d7c-97b2-5d63e82163b5" />

## Contact

For questions or comments about this project, please contact me at **xkc5159@psu.edu**.

