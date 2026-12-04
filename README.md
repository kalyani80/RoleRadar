Role Radar – Fake Job & Internship Scam Detection

OVERVIEW:

Role Radar is a Machine Learning-based project designed to detect fraudulent job and internship postings. It analyzes job descriptions and predicts whether an opportunity is Fraudulent or Legitimate.

The project aims to help students and job seekers identify potentially misleading recruitment opportunities using machine learning techniques.

FEATURES:

- Detects potentially fake job and internship postings.
- Uses multiple Machine Learning classification models.
- Compares model performance to identify the best-performing model.
- Analyzes job descriptions to generate predictions.
- Provides an interactive user interface.
- Displays prediction results in a simple and understandable format.

TECHNOLOGIES USED:

- Programming Language: Python
- Machine Learning: Scikit-learn
- Data Processing: Pandas, NumPy
- Data Visualization: Matplotlib, Seaborn
- Web Application: Streamlit
- Development Environment: Anaconda, Jupyter Notebook

PROJECT STRUCTURE:

```text
RoleRadar/
│
├── dataset/                  # Dataset files
├── models/                   # Trained ML models
├── notebooks/                # Jupyter notebooks
├── anaconda_projects/
│   └── db/
├── app.py                    # Main application
└── README.md                 # Project documentation
```

HOW IT WORKS:

1. The user enters a job or internship description.
2. The application processes the input text.
3. The selected machine learning model analyzes the description.
4. The model predicts whether the opportunity is fraudulent or legitimate.
5. The prediction is displayed on the application interface.

GETTING STARTED:

1. Clone the repository

```bash
git clone https://github.com/kalyani80/RoleRadar.git
cd RoleRadar
```

2. Create and activate a virtual environment (Optional)

```bash
conda create -n roleradar python=3.11
conda activate roleradar
```

3. Install required libraries

Install the Python libraries used by the project in your environment.

4. Run the application

```bash
streamlit run app.py
```

PROJECT OBJECTIVE:

The main objective of Role Radar is to improve awareness of fraudulent recruitment activities and help students make informed decisions when applying for jobs and internships.

It demonstrates the application of Machine Learning and text classification techniques to a real-world problem.

DEVELOPED BY:

Kalyani Narendra Thokal

B.Tech – Artificial Intelligence and Data Science

D. Y. Patil College of Engineering, Akurdi, Pune

Role Radar – Identify suspicious opportunities. Make smarter career decisions.
