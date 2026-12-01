# STAT184-F26-Assign4.3-XiruiChen

## Introduction

This repository contains my STAT 184 Assignment 4.3 project. The goal of this project is to organize and document my previous analysis of COVID-19 mortality rates by vaccination status and age group.

The analysis uses a dataset with 268,166 individual records and three variables: age group, vaccination status, and COVID-19 outcome. I use this data to compare mortality rates between vaccinated and unvaccinated individuals and to examine differences across age groups.

The repository includes the Quarto analysis document and metadata describing the data folder. The dataset is stored locally and excluded from GitHub using `.gitignore`.


## Implementation

The analysis was completed using R and Quarto. I used `read.csv()` to load the COVID-19 dataset and packages such as `dplyr` and `tidyr` to organize and summarize the data.

I used `ggplot2` to create visualizations comparing mortality rates across vaccination statuses and age groups. I also used `knitr` to format tables and `scales` to display percentages clearly.

One challenge was managing the dataset while keeping the repository organized. I addressed this by storing the CSV file in the local `data` folder, adding it to `.gitignore` to prevent uploading the raw data to GitHub, and creating a metadata file to describe the dataset.
