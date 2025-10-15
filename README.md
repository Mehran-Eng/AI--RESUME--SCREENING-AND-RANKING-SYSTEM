AI Resume Screening and Ranking System

An intelligent web application that automatically screens and ranks resumes based on a given job description.
Built with Python, NLP, and Machine Learning, this system leverages TF-IDF vectorization and cosine similarity to identify the most relevant candidates within seconds — all through a clean and interactive Streamlit interface.

🧩 Overview

Recruiters often spend hours manually analyzing resumes.
This system automates the process by comparing resumes to a job description and ranking them according to their textual similarity.

How it works:

Paste a job description

Upload resume PDFs

Instantly view ranked resumes with match scores

All processing occurs locally, ensuring data privacy — no files are uploaded to any external server.

⚙️ Technologies Used
Technology	Role / Purpose
Python 3.11+	Core programming language
Streamlit	Web interface and interactivity
PyPDF2	PDF text extraction
scikit-learn	TF-IDF & cosine similarity computation
pandas	Data handling and result tabulation
VS Code + Git	Local development and version control
🧠 System Architecture
🗂 Architecture Diagram

🔍 Core Components
1. User Interface

Input box for job description

PDF file uploader for resumes

2. Backend Processing

PDF Parsing: Extracts text from resumes using PyPDF2

Text Cleaning: Removes special symbols and prepares text

3. Feature Engineering

TF-IDF Vectorization: Converts text into numerical vectors

4. Matching & Ranking

Cosine Similarity: Measures how closely each resume matches the job description

Ranking: Displays resumes ordered by similarity score

5. Output Visualization

Results displayed in an interactive, sortable Streamlit table

🧾 Folder Structure
Resume-Screening-and-Ranking-System/
│
├── app.py                  # Main Streamlit app
├── resume_ranking.ipynb    # Jupyter notebook for model testing
├── requirements.txt         # Dependencies list
├── README.md                # Project documentation
└── .gitignore               # Ignored files for Git

🚀 Local Setup Guide

Tested on Windows 11 using PowerShell and VS Code

Step 1: Clone the Repository
git clone https://github.com/Mehran-Eng/Resume-Screening-and-Ranking-System.git
cd Resume-Screening-and-Ranking-System

Step 2: Create Virtual Environment
python -m venv venv
.\venv\Scripts\activate

Step 3: Install Dependencies
pip install -r requirements.txt

Step 4: Run the App
streamlit run app.py


The app will launch automatically at 👉 http://localhost:8501

🌟 Key Features

Upload multiple PDF resumes

Paste any job description

Automatically rank resumes by similarity score

View results in a sortable, interactive table

Fully offline and secure

🔍 How It Works Internally

Text Extraction: Extracts and cleans text from uploaded resumes.

Vectorization: Uses TfidfVectorizer to convert text into numerical form.

Similarity Computation: Calculates cosine similarity between resumes and job description.

Ranking: Displays a sorted list with scores using pandas DataFrame.

🔮 Future Improvements

Integrate BERT-based semantic similarity for deeper text understanding

Add Firebase authentication for admin access

Visualize resume keyword trends with charts

Allow CSV/PDF export of ranked results

Deploy to Streamlit Cloud for public access

