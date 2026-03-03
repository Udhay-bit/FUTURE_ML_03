Automated Resume Screening and Ranking System
Project Overview
This project develops an automated resume screening and ranking system using Natural Language Processing (NLP) techniques. The system is designed to efficiently evaluate job applicants by comparing their resumes against a specific job description, providing objective scores, rankings, and identifying critical skill gaps. This streamlines the initial recruitment phase, making the process faster, more consistent, and data-driven.

Objective
The primary goal is to build an ML system capable of:

Reading and preprocessing resume text data.
Extracting key skills and relevant keywords from resumes and job descriptions.
Comparing resumes with a job description to quantify relevance.
Ranking candidates based on their suitability for the role.
Highlighting missing or required skills to identify skill gaps.
Features Implemented
Text Preprocessing: Cleaning and normalizing text data (lowercasing, punctuation/number removal, tokenization, stop word removal, lemmatization).
Skill Extraction: Identification of relevant technical and soft skills from processed texts.
TF-IDF Vectorization: Conversion of text into numerical feature vectors.
Cosine Similarity: Calculation of textual similarity between resumes and the job description.
Candidate Ranking: Sorting candidates by their similarity scores.
Skill Gap Analysis: Detailed comparison of candidate skills against job requirements.
How it Works
1. Data Loading and Preparation
The system starts by loading a dataset of resumes and a sample job description. Initial inspection ensures data quality and readiness for NLP tasks.

2. Text Preprocessing
Raw text from resumes and the job description undergoes a series of cleaning steps:

Lowercasing: All text is converted to lowercase to ensure case-insensitive matching.
Punctuation and Number Removal: Non-alphabetic characters are removed.
Tokenization: Text is broken down into individual words (tokens).
Stop Word Removal: Common words (e.g., 'the', 'is', 'a') that do not carry significant meaning are removed.
Lemmatization: Words are reduced to their base or root form (e.g., 'running' to 'run').
3. Skill Extraction
A predefined list of skills is used to identify and extract key skills present in each preprocessed resume and the job description. This creates a structured representation of skills for comparison.

4. Vectorization and Similarity Calculation
TF-IDF Vectorization: The preprocessed texts are transformed into numerical TF-IDF vectors. TF-IDF (Term Frequency-Inverse Document Frequency) assigns weights to words based on their frequency in a document and rarity across all documents, highlighting important terms.
Cosine Similarity: The cosine similarity between each resume's TF-IDF vector and the job description's TF-IDF vector is calculated. This metric ranges from 0 to 1, where a higher score indicates greater textual similarity and a stronger match.
5. Candidate Ranking and Skill Gap Identification
Ranking: Candidates are ranked in descending order based on their cosine similarity scores, with higher scores indicating a more relevant candidate.
Skill Gaps: For the top-ranked candidates, their extracted skills are compared against the skills required in the job description. Any skills present in the job description but missing from the candidate's resume are identified as skill gaps.
Key Findings from Sample Run
The NLP model successfully transformed unstructured text into quantifiable metrics, enabling objective ranking.
Scoring Logic: Resumes are scored based on textual relevance quantified by cosine similarity of TF-IDF vectors.
Candidate Ranking: Data Science candidates, especially those with strong overlaps in technical skills like Python, Machine Learning, SQL, and Data Visualization, consistently ranked highest. Candidates from unrelated categories (e.g., HR, Web Development) naturally received lower scores, demonstrating the model's filtering efficacy.
Identified Skill Gaps: Even top-ranked candidates for a Data Scientist role showed specific skill gaps (e.g., numpy, data analysis, communication). Less relevant candidates exhibited extensive skill gaps across most technical requirements.
Installation and Setup
To run this notebook, you'll need the following libraries:

pip install pandas nltk scikit-learn
Additionally, you'll need to download NLTK data:

import nltk
nltk.download('punkt')
nltk.download('wordnet')
nltk.download('stopwords')
Usage
Clone the repository (if applicable).
Open the Jupyter Notebook environment.
Run cells sequentially to load data, preprocess text, extract skills, calculate similarities, and generate rankings and skill gap analysis.
Modify the sample_job_description and the skill_list to adapt the system to different job roles and industry-specific skills.
Future Enhancements
Skill Weighting: Implement a mechanism to assign different importance weights to skills based on job criticality.
Advanced NLP Models: Explore word embeddings (e.g., Word2Vec, BERT) for capturing semantic similarity beyond keyword matching.
Fuzzy Matching: Incorporate fuzzy matching for skill extraction to account for variations in phrasing and synonyms.
User Interface: Develop a simple web interface for easier interaction and visualization of results.
License
This project is licensed under the MIT License - see the LICENSE file for details.
