# 💜 DecodeLabs AI Internship – Project 3
## 🤖 AI Recommendation Logic: Tech Stack Recommender

<p align="center">
  <img src="AI%20Career%20Recommendation%20Workflow%20Animation.gif" alt="AI Career Recommendation Workflow Animation" width="800"/>
</p>

<p align="center">
  <b>✨ Discover Your Career Path Through Your Technical Skills! ✨</b>
</p>

---

## 📌 Project Overview

The **Tech Stack Recommender** is a simple AI-based career recommendation system that suggests suitable career paths based on a user's technical skills.

It uses **TF-IDF Vectorization** and **Cosine Similarity** to compare user-provided technical skills with career skill requirements and identify the most relevant career matches.

The system accepts at least three technical skills and displays up to three career recommendations ranked by similarity score.

## 🎯 Project Objective

To develop a skill-based career recommendation system that:

- Accepts technical skills from users.
- Matches user skills with career requirements.
- Calculates similarity scores using Cosine Similarity.
- Ranks matching career profiles.
- Displays the Top 3 relevant career recommendations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming language |
| 🐼 Pandas | Dataset creation and manipulation |
| 🤖 Scikit-learn | Machine learning utilities |
| 📊 TF-IDF Vectorization | Converts text into numerical vectors |
| 📐 Cosine Similarity | Measures similarity between skill vectors |
| ☁️ Google Colab | Development and execution environment |

## ⚙️ How the Project Works

1. **Skill Input:** The user enters at least three technical skills separated by commas.
2. **Dataset Preparation:** Career profiles and their associated technical skills are loaded.
3. **TF-IDF Vectorization:** Career skill descriptions are converted into numerical vectors.
4. **User Skill Processing:** The user's skills are transformed using the same TF-IDF vectorizer.
5. **Similarity Calculation:** Cosine Similarity calculates the match between user skills and career profiles.
6. **Ranking:** Career profiles are sorted according to their similarity scores.
7. **Recommendation:** The system displays up to three relevant career recommendations.

## 📂 Dataset Information

The original `raw_skills.csv` dataset referenced in the project instructions was not available in the provided resources. Therefore, a sample dataset was created manually for demonstration and testing.

The dataset contains **10 career profiles**:

1. Data Scientist
2. Machine Learning Engineer
3. Data Analyst
4. DevOps Engineer
5. Cloud Engineer
6. Android Developer
7. Web Developer
8. Cybersecurity Analyst
9. AI Engineer
10. Database Administrator

Each career profile contains a collection of technical skills used for similarity-based matching.

## 💻 Sample Results

The following examples demonstrate the system's recommendation output.

| User-Provided Skills | Top Career Recommendation |
|---|---|
| Python, SQL, Power BI | Data Analyst |
| Kotlin, Java, Android Studio, Firebase | Android Developer |
| Python, Machine Learning, TensorFlow | Machine Learning Engineer |

### 📊 Example Recommendation Output

For the input:

`Python, SQL, Machine Learning`

The system generated:

| Rank | Career | Similarity Score |
|---|---|---:|
| 🥇 1 | Data Scientist | 0.586154 |
| 🥈 2 | Machine Learning Engineer | 0.540923 |
| 🥉 3 | AI Engineer | 0.248830 |

*Similarity scores represent textual similarity, not job eligibility or employment probability.*

## 📸 Project Screenshots

### 1. Project Introduction
[🖼️ View Screenshot](01_Project_Introduction.png.jpeg)

![Project Introduction](01_Project_Introduction.png.jpeg)

### 2. Dataset Creation
[🖼️ View Screenshot](02_Dataset_Creation.png.jpeg)

![Dataset Creation](02_Dataset_Creation.png.jpeg)

### 3. TF-IDF Implementation
[🖼️ View Screenshot](03_TFIDF_Implementation.png.jpeg)

![TF-IDF Implementation](03_TFIDF_Implementation.png.jpeg)

### 4. Recommendation Logic
[🖼️ View Screenshot](04_Recommendation_Logic.png.jpeg)

![Recommendation Logic](04_Recommendation_Logic.png.jpeg)

### 5. Data and Recommendation Results
[🖼️ View Screenshot](05.%20Data-Results.jpeg)

![Data and Recommendation Results](05.%20Data-Results.jpeg)

### 6. Final Interactive Output
[🖼️ View Screenshot](06_Final_Interactive_Output.png.jpeg)

![Final Interactive Output](06_Final_Interactive_Output.png.jpeg)

## 🚀 Run the Project

The complete implementation is available in the Google Colab notebook.

📓 **[Open Project 3 Jupyter Notebook](DecodeLabs_AI_Project3_Tech_Stack_Recommender.ipynb)**

To run the project:

1. Download the `.ipynb` notebook.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the downloaded notebook.
4. Select **Runtime → Run all**.
5. Enter at least three technical skills when prompted.
6. View the recommended career paths and similarity scores.

## 🧪 Features Implemented

- ✅ Custom career skills dataset.
- ✅ TF-IDF text vectorization.
- ✅ Cosine Similarity calculation.
- ✅ Skill-based career matching.
- ✅ Top 3 recommendation ranking.
- ✅ Minimum three-skill input validation.
- ✅ Zero-similarity result filtering.
- ✅ Interactive user input and output.

## ⚠️ Limitations

- The dataset contains only 10 career profiles.
- Recommendations depend on the technical skills included in the dataset.
- Similarity scores indicate textual similarity rather than actual career suitability.
- The system does not use a separately trained predictive machine learning model.
- The recommendations are intended for demonstration and learning purposes.

## 📚 Key Learnings

Through this project, I explored:

- Text preprocessing and feature extraction.
- TF-IDF Vectorization.
- Cosine Similarity.
- Basic recommendation system logic.
- Dataset preparation using Pandas.
- Interactive Python programming.
- Evaluating similarity-based recommendations.

## 🏁 Conclusion

The **Tech Stack Recommender** demonstrates how TF-IDF Vectorization and Cosine Similarity can be used to develop a basic skill-based career recommendation system.

It provides a practical introduction to text processing, similarity measurement and recommendation logic using Python and Scikit-learn.

---

<p align="center">
  💜 <b>Developed by Adeeba Nousheen</b> 💜
  <br/>
  🏢 DecodeLabs AI Internship | Project 3
  <br/>
  ✨ Explore • Learn • Recommend • Grow ✨
</p>
