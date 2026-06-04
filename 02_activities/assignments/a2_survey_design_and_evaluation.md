# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `2`

Describe the purpose of your survey:
```
The purpose of the survey is to identify what voters want from my party and the party's leader. It may include certain policy measures, the party's diplomatic stance, and the leader's leadership style. 
```

Describe your target population, sampling frame, sampling units, and observational units:
```
You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.

Target population: Individiuals aged 18 and more, with voting rights. 
Sampling frame: it would be ideal to use the National Register of Electors, but upon my researh, it doesn't seem to provide individual phone numbers. Thus, it would be a polling company's panel of Canadian electors. 
Sampling units: individual electors
```

Your 5-10 question survey:
```
1. What is your gender?
(1) Male (2) Female (3) non-binary
2. In which age group do you belong to?
(1) 18-29 (2)30-39 (3)40-49 (4)50-59 (5)60-69 (6)70 or older 
3. Which political party do you support most?
(1) Party A (2) Party B (3) Party C (4) None
4. What is the most important political agenda for you?
(1) Economy (2) Diplomacy (3) Safety (4) Social justice and redistribution (5) Environment (6) Other
5. What is the second most important political agenda for you?
(1) Economy (2) Diplomacy (3) Safety (4) Social justice and redistribution (5) Environment (6) Other
6. Which is more important for you when voting for a candidate?
(1) the party that the candidate belongs to (2) the candidate's individual trait
7. Given the current political situation in Canada, what leadership style do you think would be beneficial for Canada?
(1) A leader who collaborates closely with provincial premiers to find consensus, even if it takes longer
(2) A leader who is willing to make tough, independent choices to get immediate results.
8. write your question here... (optional)
9. write your question here... (optional)
10. write your question here... (optional)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type
This is a sample survey with a cross-sectional design. It used a stratified probability sampling. the sample design is a stratified two-phase design based on the 2021 Census of Population. 
2. Sample size
A field sample of approximatively 50000 units was used. Among them, about 40000 invitation letters to the electronic questionnaire were sent to selected households across Canada. A completion of 24000 questionnaires was expected. 
3. Target population
The target population is the Canadian population aged 15 years and over, living in the 10 provinces of Canada. Individuals residing in Yukon, the Northwest Territories, and Nunavut are excluded.
4. Sampling frame
The sampling frame consists of the combination of landline and cellular telephone numbers from Census and various administrative sources with Statistics Canada's dwelling frame.
5. Survey mode(s) 
Survey responses were collected either through an electronic questionnarie or CATI. The respondents had the choice between French and English. 
6. Timeline
Data collection was from 2018-09-04 to 2018-12-28.
7. Response rate
The overall response rate is 41.9%
8. Weights
The weight factor WGHT_PER is included. It is applied to make the survey results representative of the population. Bootstrap weights were also created for the purpose of design-based variance estimation.
9. Data processing
A series of both authomatic and manual checks were done to ensure the consistency of survey data. For example, they checked the respondent age against the respondent birth date. For automatic check, the CATI system was used. 
10. Cleaning, imputation, etc
Except in a few cases, the survey used similar donor records with highest matches to fill in missing data.
11. Sources of error
sampling error: estimates based on a sample varies from sample to sample. It happens because the survey is based on a sample instead of a complete census.
Non-sampling error: it includes imperfect coverage, non-response, response errors, and processing errors.
12. Limitations, known biases, etc
Non-response bias is one of the known biases. to reduce this bias, for the 2018 gss, adjustment such as income and household composition were used to model and adjust nonresponse.

13. Link to documentation and any additional sources used
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234#a2
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
