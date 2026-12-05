# Resume Screening and Candidate Ranking System

## Machine Learning Task 3 – Future Interns (2026)

## 1. Project Overview

This project is an NLP-based Resume Screening and Candidate Ranking System. It compares candidate resumes with a given job description, calculates similarity scores, extracts relevant skills, identifies missing skills, and ranks resumes based on their relevance to the job role.

The project demonstrates how Natural Language Processing (NLP) and Machine Learning techniques can support the resume screening process.

## 2. Project Objectives

- Read and process resume text.
- Clean and preprocess unstructured resume data.
- Extract relevant skills from resumes.
- Process job descriptions.
- Calculate resume-to-job similarity scores.
- Rank candidates based on matching scores.
- Identify missing skills.
- Visualize candidate matching results.

## 3. Dataset

**Dataset:** Resume Dataset

**Source:** [Kaggle – Resume Dataset](https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset)

The dataset contains 2,484 resume records and four original columns:

- ID
- Resume_str
- Resume_html
- Category

The `Resume_str` column is used for text processing and resume matching.

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Regular Expressions (re)
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity
- Matplotlib
- Seaborn
- Jupyter Notebook
- Joblib

## 5. Project Workflow

### Step 1: Data Loading
Loaded the resume dataset using Pandas.

### Step 2: Data Inspection
Inspected dataset dimensions, columns, missing values, and resume categories.

### Step 3: Text Cleaning
Performed text preprocessing:
- Converted text to lowercase.
- Removed HTML tags.
- Removed special characters.
- Removed extra spaces.

### Step 4: Skill Extraction
Created a predefined skill dictionary containing technical and professional skills.

Extracted matching skills from each cleaned resume.

### Step 5: Job Description Processing
Created a sample Data Scientist job description and extracted its required skills.

### Step 6: Resume Matching
Used TF-IDF vectorization to convert resume text and job description text into numerical features.

Applied cosine similarity to calculate how closely each resume matches the job description.

### Step 7: Candidate Ranking
Ranked resumes in descending order according to their similarity scores.

### Step 8: Missing Skill Identification
Compared extracted resume skills with the required job skills to identify missing skills.

### Step 9: Visualization
Created a bar chart displaying the top 10 candidate matching scores.

### Step 10: Result Export
Exported ranked candidate results to a CSV file.

## 6. Candidate Matching Visualization

The following chart displays the top 10 resumes ranked according to their similarity to the sample Data Scientist job description.

![Top 10 Candidates - Resume Matching Scores](Screenshots/top_candidates.png)

The chart shows that the highest-ranked resume has approximately 35% text similarity with the sample job description.

**Note:** Similarity scores measure textual overlap, not actual candidate competence or probability of being hired.

## 7. Output

The system generates:

- Cleaned resume text.
- Extracted skills.
- Job description required skills.
- Resume matching scores.
- Ranked candidate results.
- Missing skill information.
- Candidate matching visualization.
- CSV file containing ranking results.

## 8. Project Structure

```text
Resume_Screening_System/
│
├── data/
│   ├── data/
│   └── Resume/
│
├── notebook/
│   └── resume_screening.ipynb
│
├── Screenshots/
│   └── top_candidates.png
│
├── models/
│   ├── tfidf_vectorizer.pkl
│   └── job_config.pkl
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 9. How to Run the Project

1. Clone the GitHub repository.
2. Install the required Python libraries.
3. Place the permitted resume dataset files in the `data` folder.
4. Open `notebook/resume_screening.ipynb` in VS Code or Jupyter Notebook.
5. Run the notebook cells in order.
6. Enter or modify the job description.
7. View the candidate rankings and matching scores.

Install dependencies using:

```bash
python -m pip install -r requirements.txt
```

## 10. Limitations

- Skill extraction uses a predefined dictionary and may miss relevant skills.
- TF-IDF and cosine similarity measure text similarity rather than actual job performance.
- The system uses a sample job description.
- The matching method has not been validated against real recruitment outcomes.
- The system requires human review and should not automatically accept or reject candidates.

## 11. Responsible Use

This project is intended for educational and decision-support purposes.

Candidate rankings must not be treated as final hiring decisions. Recruiters should independently review resumes, qualifications, experience, and relevant evidence.

Personal information in resumes must be protected. Original resumes and identifiable candidate data should not be published in a public repository without appropriate permission.

## 12. Conclusion

The Resume Screening and Candidate Ranking System demonstrates how NLP techniques can be used to process resume text, extract skills, compare resumes with job descriptions, rank candidates, and identify potential skill gaps.

This project provides a beginner-friendly implementation of an explainable resume matching workflow using Python and Scikit-learn.

## 13. Internship Information

**Organization:** Future Interns

**Track:** Machine Learning (ML)

**Task:** Task 3 – Resume / Candidate Screening System

**Year:** 2026

**GitHub Repository:** FUTURE_ML_03