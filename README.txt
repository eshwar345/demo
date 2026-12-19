# Job Sentinel
### An Exploratory Data Analysis Project for Identifying Potentially Suspicious Job-Posting Patterns

## Project Overview

Job Sentinel is a Python-based web scraping and Exploratory Data Analysis (EDA) project focused on examining online job listings and identifying patterns that may warrant further investigation.

The project collects job-posting information from Remote OK's Data Analyst jobs page and analyses observable characteristics such as company names, job locations, salary disclosures, and listing frequency.

By combining web scraping, data preprocessing, statistical analysis, and visualization, Job Sentinel explores patterns in online recruitment data and demonstrates how data analytics can support a more informed examination of job postings.

 Important:  This project identifies patterns for further investigation. It does not independently verify or classify a job posting as fake or a ghost job.

## Project Objectives

- Collect job-listing information through automated web scraping.
- Clean and preprocess the collected dataset.
- Examine salary disclosure patterns across job listings.
- Identify frequently occurring companies and job locations.
- Analyse company listing frequency within the collected dataset.
- Explore relationships between job location, company listing patterns, and salary disclosure.
- Apply statistical hypothesis testing to investigate whether salary disclosure is associated with job location.
- Present findings through clear and meaningful visualizations.

## Data Collection

 Source:  [Remote OK – Data Analyst Jobs](https://remoteok.com/remote-data-analyst-jobs)

The project uses Selenium and BeautifulSoup to access the webpage, retrieve job-listing elements, and extract available information.

### Extracted attributes

| Attribute  	| Description 				     |
|---------------|--------------------------------------------|
| `title`    	| Job title 				     |
| `company`  	| Company name 			 	     |
| `location` 	| Listed job location 			     |
| `salary`      | Salary information detected in the listing |
| `description` | Text extracted from the job listing card   |
| `job_url`     | Job listing URL 			     |

The extracted records are stored in a CSV file named `jobs.csv` for subsequent analysis.

## Data Preprocessing

The collected data undergoes the following preprocessing steps:

- Inspecting dataset structure and data types.
- Identifying and removing duplicate records.
- Examining missing values.
- Cleaning text columns and removing unnecessary whitespace.
- Standardising blank text values.
- Calculating listing-text length.
- Creating analysis variables for salary disclosure, company listing frequency, job level, skill keyword count, and location grouping.

Missing values are handled carefully rather than automatically replacing them with assumptions.

## Exploratory Data Analysis

The analysis is organised into three levels.

### 1. Univariate Analysis

Examines individual variables independently.

Key analyses:
- Salary disclosure distribution.
- Top job locations.
- Top companies by listing frequency.

Visualizations:
- Bar charts.
- Horizontal bar charts.

### 2. Bivariate Analysis

Examines relationships between two variables.

Key analyses:
- Job location versus salary disclosure.
- Company listing pattern versus salary disclosure.

Visualizations:
- Stacked bar chart.
- Grouped bar chart.

### 3. Trivariate Analysis

Examines three variables together.

 Variables: 
- Job location.
- Company listing pattern.
- Salary disclosure.

The analysis investigates how salary disclosure varies across location and company-listing-pattern combinations.

Visualization:
- Heatmap showing salary-disclosure percentages, with low-sample-size cells masked to reduce misleading interpretation.

## Statistical Hypothesis Testing

The project applies the  Chi-Square Test of Independence  to investigate the relationship between job location and salary disclosure.

 Research Question: 

Is salary disclosure statistically associated with the location of a job listing?

 Null Hypothesis (H0): 

Job location and salary disclosure are independent.

 Alternative Hypothesis (H1): 

Job location and salary disclosure are associated.

 Significance Level:  0.05

 Statistical Method:  Chi-Square Test of Independence.

 Effect Size:  Cramér's V.

The analysis also checks expected frequencies before interpreting the test result. Missing locations are excluded, and less frequent actual locations are grouped into an "Other locations" category for the test.

The result indicates statistical association, if supported by the data; it does not establish causation.

## Technologies and Libraries

| Technology 	   | Purpose 					  |
|------------------|----------------------------------------------|
| Python 	   | Core programming language 			  |
| Selenium 	   | Browser automation and webpage access 	  |
| BeautifulSoup	   | HTML parsing and data extraction 		  |
| Pandas 	   | Data manipulation and preprocessing 	  |
| NumPy 	   | Numerical operations and feature engineering |
| Matplotlib 	   | Data visualization 			  |
| Seaborn 	   | Statistical visualization 			  |
| SciPy 	   | Statistical hypothesis testing 		  |
| Jupyter Notebook | Interactive development and analysis 	  |

## Project Workflow

1. Access the Remote OK job listings page.
2. Automate webpage interaction using Selenium.
3. Parse the webpage using BeautifulSoup.
4. Extract available job-listing information.
5. Export the collected data to CSV.
6. Load and preprocess the dataset using Pandas.
7. Engineer variables required for analysis.
8. Perform univariate, bivariate, and trivariate analysis.
9. Conduct Chi-Square hypothesis testing.
10. Interpret the results and document project limitations.

## Installation and Execution

### Prerequisites

- Python 3.10 or later recommended.
- Google Chrome browser.
- ChromeDriver-compatible Selenium environment.
- Jupyter Notebook or JupyterLab.

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd Job-Sentinel
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn beautifulsoup4 selenium scipy requests scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the notebook

Open the Job Sentinel notebook and execute the cells sequentially.

The data collection section accesses the source webpage and creates `jobs.csv`. The subsequent sections load this file and perform preprocessing and analysis.

 Note:  Selenium requires a compatible browser environment. Selenium Manager can manage the driver in supported configurations. Changes to the source website's HTML structure may require updates to the extraction logic.

## Project Limitations

This project has several important limitations:

1.  Single data snapshot:  The analysis represents listings collected during one scraping session. It does not track vacancies over time.
2.  No independent job verification:  The project does not verify whether a company or vacancy is genuine.
3.  Company repetition:  Multiple listings from the same company do not automatically indicate suspicious recruitment activity.
4.  Salary extraction:  Salary detection is based on the presence of an extracted salary string. Currency, pay period, and salary ranges are not standardised.
5.  Listing-card text:  The extracted description field contains the full job-card text, not a verified full job description. Therefore, description length and keyword counts should not be interpreted as reliable measures of actual job-description content.
6.  Statistical interpretation:  Hypothesis testing identifies associations, not causation. The Chi-Square test also depends on expected-frequency assumptions and the independence of observations.

The findings should therefore be interpreted as exploratory indicators rather than definitive evidence of fraudulent or ghost job postings.

## Future Enhancements

Potential directions for further development include:

- Collecting job listings periodically to analyse changes over time.
- Tracking repeated job URLs and similar job titles across multiple snapshots.
- Adding more job platforms to broaden the dataset.
- Improving salary extraction and standardisation.
- Extracting complete job descriptions where permitted.
- Developing more reliable indicators for identifying potentially suspicious listings.
- Evaluating suspicious patterns against independently verified job-posting information.

## Key Learning Outcomes

Through this project, I developed practical experience in:

- Web scraping and browser automation.
- HTML parsing and structured data extraction.
- Data cleaning and feature engineering.
- Exploratory Data Analysis.
- Univariate, bivariate, and trivariate analysis.
- Data visualization.
- Statistical hypothesis testing.
- Interpreting analytical findings and limitations.

## Conclusion

Job Sentinel demonstrates how Python-based data collection and exploratory analytics can be applied to recruitment-related data.

Rather than making unsupported claims about whether a job is fake, the project focuses on identifying observable patterns, examining relationships between listing characteristics, and using statistical methods to support evidence-based interpretation.

The project represents a practical application of data analytics to a real-world problem and provides a foundation for more advanced recruitment-data analysis.

---Developed as part of my Data Analytics learning journey at .