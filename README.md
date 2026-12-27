# 🛡️ InternShield - AI Internship Scam Detector

**InternShield** is an AI-powered web application designed to protect students and job seekers from fraudulent internship postings using Machine Learning, keyword analysis, and behavioral risk assessments.

---

## ✨ Key Features
* **AI Scam Probability Checker:** Analyzes company names, titles, and job descriptions using TF-IDF vectorization and Logistic Regression to calculate scam likelihood.
* **Red-Flag Keyword Detection:** Automatically scans postings for common scam triggers (e.g., registration fees, upfront deposits, guaranteed placement).
* **Behavioral Risk Assessment:** A 6-point psychological check to evaluate behavioral red flags in an offer.
* **Personal History Dashboard:** Tracks and displays all past internship and behavioral checks stored in MongoDB.

---

## 🛠️ Tech Stack
* **Backend:** Python, Flask, Flask-CORS
* **Machine Learning:** Scikit-Learn (TF-IDF + Logistic Regression), NumPy
* **Database:** MongoDB (`pymongo`)
* **Frontend:** HTML, CSS, JavaScript

---

## 🚀 How to Run Locally

### Prerequisites
* Python 3.8+ installed
* Local MongoDB server running on `mongodb://localhost:27017/`

### Installation Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Intern-shield
   ```

2. **Install required Python packages:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start the Flask server:**
   ```bash
   python app.py
   ```

4. **Open in your browser:**
   Visit `http://127.0.0.1:5000`
