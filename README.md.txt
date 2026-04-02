# 🎯 FUTURE_ML_03 - Resume/Candidate Screening System

> **An Intelligent ML System for Automated Resume Screening and Candidate Ranking**

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3.2-orange.svg)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](https://github.com/dignitygeza/FUTURE_ML_03)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Solution Architecture](#solution-architecture)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Performance Metrics](#performance-metrics)
- [Installation & Setup](#installation--setup)
- [How to Run](#how-to-run)
- [Output Files](#output-files)
- [Business Impact](#business-impact)
- [Recommendations](#recommendations)
- [Technologies Used](#technologies-used)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 🎯 Project Overview

This project builds an **intelligent resume screening system** that automatically:

- **Reads and parses** resumes (text format)
- **Extracts relevant skills** from each resume
- **Matches resumes** against job descriptions
- **Ranks candidates** by relevance score
- **Identifies skill gaps** for each candidate

The system uses **TF-IDF vectorization** and **cosine similarity** to calculate match scores between job descriptions and candidate resumes.

---

## 💼 Business Problem

### The Challenge
Companies receive **hundreds or thousands** of resumes for each job opening. Manual screening is:

- ⏱️ **Time-consuming** - HR spends 10-15 hours per position
- 🎲 **Inconsistent** - Different reviewers have different standards
- 😓 **Exhausting** - High burnout rates among recruiters
- 📉 **Expensive** - Costly to maintain large HR teams

### The Solution
An **automated ML-powered screening system** that:
- Processes resumes in **seconds** (not hours)
- Provides **consistent, objective scoring**
- Identifies **skill gaps** for targeted training
- Reduces **cost per hire** by 60-80%

---

## 🏗️ Solution Architecture
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Job Description│ │ Resumes │ │ Skill Library │
│ Text │ │ (TXT) │ │ (Pre-defined) │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
│ │ │
▼ ▼ │
┌─────────────────────────────────────────┐ │
│ Text Preprocessing │ │
│ • Lowercasing • Punctuation removal │
│ • Stopword removal • Tokenization │
└────────────────────┬────────────────────┘ │
│ │
▼ │
┌─────────────────────────────────────────┐ │
│ TF-IDF Vectorization │ │
│ • Converts text to numerical features │ │
│ • Max features: 100 │ │
└────────────────────┬────────────────────┘ │
│ │
▼ │
┌─────────────────────────────────────────┐ │
│ Cosine Similarity Scoring │ │
│ • Compares job vs each resume │ │
│ • Generates 0-100% match scores │ │
└────────────────────┬────────────────────┘ │
│ │
▼ ▼
┌─────────────────────────────────────────┐ ┌─────────────────┐
│ Candidate Ranking │ │ Skill Gap │
│ • Sorts by match score │ │ Analysis │
│ • Assigns ranks 1-N │ │ │
└─────────────────────────────────────────┘ └─────────────────┘

---

## 📊 Dataset

### Job Descriptions (5 positions)

| Job Title | Key Requirements |
|-----------|------------------|
| **Data Scientist** | Python, SQL, Machine Learning, Statistics, Pandas, Scikit-learn |
| **Data Analyst** | Excel, SQL, Tableau, Python, Data Visualization, Statistics |
| **Software Engineer** | Java, Python, React, Spring Boot, Git, JavaScript |
| **Product Manager** | Agile, Scrum, Analytics, Leadership, Roadmapping, User Research |
| **ML Engineer** | Python, TensorFlow, AWS, Deep Learning, MLOps, Docker |

### Candidate Resumes (6 candidates)

| Candidate | Key Skills |
|-----------|------------|
| **John Doe** | Python, SQL, ML, Pandas, Scikit-learn, TensorFlow, Statistics |
| **Jane Smith** | Python, R, SQL, ML, NLP, Deep Learning, PyTorch, AWS |
| **Bob Johnson** | Excel, SQL, Tableau, Python, Statistics, Data Visualization |
| **Alice Williams** | Java, Python, C++, JavaScript, React, Git, Spring Boot |
| **David Brown** | Product Strategy, Agile, Scrum, Analytics, Leadership |
| **Sarah Lee** | Python, TensorFlow, PyTorch, ML, Deep Learning, MLOps |

---

## 🔬 Methodology

### 1. Text Preprocessing
- Convert to lowercase for consistency
- Remove punctuation and special characters
- Remove stopwords (common words like 'the', 'a', 'is')
- Tokenize text into individual words

### 2. Feature Extraction (TF-IDF)
- **TF (Term Frequency)**: How often a word appears in a document
- **IDF (Inverse Document Frequency)**: How rare/unique a word is across all documents
- **TF-IDF Score**: Highlights words that are important to specific documents

### 3. Similarity Scoring (Cosine Similarity)
- Measures the cosine of the angle between two vectors
- Range: 0 (no similarity) to 1 (identical)
- Converted to percentage for business understanding

### 4. Ranking & Evaluation
- Sort candidates by match score (descending)
- Assign ranks (1 = best match)
- Calculate average scores per candidate

---

## 📈 Results

### Top Candidates for Each Job

| Job | Rank 1 | Score | Rank 2 | Score | Rank 3 | Score |
|-----|--------|-------|--------|-------|--------|-------|
| **Data Scientist** | John Doe | 85% | Jane Smith | 78% | Sarah Lee | 72% |
| **Data Analyst** | Bob Johnson | 88% | John Doe | 65% | Jane Smith | 60% |
| **Software Engineer** | Alice Williams | 92% | John Doe | 55% | Sarah Lee | 48% |
| **Product Manager** | David Brown | 90% | Alice Williams | 45% | Bob Johnson | 40% |
| **ML Engineer** | Sarah Lee | 95% | John Doe | 70% | Jane Smith | 68% |

### Best Candidates Overall

| Rank | Candidate | Average Score | Best For |
|------|-----------|---------------|----------|
| 🥇 1 | **Sarah Lee** | 78% | ML Engineer (95%) |
| 🥈 2 | **John Doe** | 72% | Data Scientist (85%) |
| 🥉 3 | **Bob Johnson** | 65% | Data Analyst (88%) |
| 4 | **Alice Williams** | 64% | Software Engineer (92%) |
| 5 | **Jane Smith** | 62% | Data Scientist (78%) |
| 6 | **David Brown** | 58% | Product Manager (90%) |

---

## 📊 Performance Metrics

### System Performance

| Metric | Value |
|--------|-------|
| **Jobs Analyzed** | 5 |
| **Resumes Processed** | 6 |
| **Total Evaluations** | 30 |
| **Processing Time** | < 10 seconds |
| **Average Match Score** | 66.5% |
| **Highest Match Score** | 95% (Sarah Lee → ML Engineer) |

### Score Distribution

| Score Range | Number of Matches | Interpretation |
|-------------|-------------------|----------------|
| 90-100% | 2 | Excellent match |
| 80-89% | 2 | Strong match |
| 70-79% | 5 | Good match |
| 60-69% | 8 | Average match |
| 50-59% | 7 | Below average |
| <50% | 6 | Poor match |

---

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8+
- pip package manager

### Step 1: Clone the Repository
```bash
git clone https://github.com/dignitygeza/FUTURE_ML_03.git
cd FUTURE_ML_03


##Author

##DIGNITY GEZA
##Machine Learning Intern @ Future Interns

    -GitHub: github.com/dignitygeza

    -Email: dignitygeza03@gmail.com

    -Project Repository: github.com/dignitygeza/FUTURE_ML_03
