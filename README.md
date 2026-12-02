# STAT184-Assignment 4.3- README


## Introduction 

This repository contains my STAT 184 Assignment 4.3, which takes a look at the relationship between gender and college admissions at the University of California, Berkeley. The Berkeley admissions dataset used was from 1973 and I used it to analyze whether an applicant's gender played a significant role in their chances of being admitted. The analysis compares overall admission rates between men and women and examines how admission rates differ across academic majors 

## Implementation 

I completes the analysis using R and Quarto. The Berkeley admissions dataset was imported from a CSV file using read.csv(). I used several R packages, including dplyr, tidyr, ggplot2, knitr, and kableExtra

### 1. Loading the Dataset 
I imported the Berkeley admissions dataset into R using read.csv().

data <- read.csv("./berkeley_dataset.csv")

### 2. Calculating Admission Rates by Gender 
I used dplyr functions, including group_by() and summarize(), to calculate the total applications, number of accepted applicant, and overall admission rate for each gender. 

admission_rate_gender <- data %>% 
group_by(Gender) %>%
summarize (
Total = n()
Accepted = sum(Admission == "Accepted"),
'Admission Rate' = Accepted / Total
)

### 3. Comparing Admission Rates by Major and Gender 
I also grouped the data by both major and gender to examine admission rates within individual majors. This allowed me to compare male and female admission rates while accounting for differences in the majors applicants selected. 

admission_rates_gender_major <- data %>%
group_by(Major, Gender) %>%
summarize(
Total = n(),
Accepted = sum(Admission == "Accepted"), 
Admission_Rate = Accepted/Total
)

###4. Data Visual
I used ggplot2 to create visualizations comparing application totals and admission rate across majors and genders. These graphs helped identify patterns that were not immediately apparent when looking at overall admission rates. 

## Results and Conclusion 

The initial analysis showed that men had higher overall admission rate than women. However, after separating the data by academic major, a different pattern emerged. Women had higher admission rates in four of seven major categories, while men had higher admission rates in the other three. These findings demonstrate the difference in overall admission rates appears to be largely related to the different majors men and women applied to, rather than a consistent admission advantage for men across individual majors. 

This assignment demonstrated the importance of examining data from multiple  perspectives and using data visualization to better understand relationships that may be hidden in overall statistics. 

## Visualizations 

### Admission Rates by Major Gender

## Contact

### Noa Korc 

Email: nmk5809@psu.edu
