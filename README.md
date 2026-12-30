<h1 align="center">Muhammed Hussien</h1>

<h3 align="center">AI/ML Engineer | Intelligent Systems Student</h3>

<p align="center">
I build machine learning models and serve them through FastAPI.<br/>
I study Intelligent Systems at the Faculty of Artificial Intelligence, Menoufia University (Class of 2027).
</p>

<p align="center">
<a href="https://muhammed-hussien.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge"/></a>
<a href="https://www.linkedin.com/in/muhammed-hussien-a0a426333/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"/></a>
<a href="mailto:muhammeeddhussien.1@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-C5221F?style=for-the-badge"/></a>
</p>

---

<h2 align="center">Featured Projects</h2>

### [Spam or Ham SMS Classifier API](https://github.com/muhammeedd1/Spam-or-Ham-SMS-Classifier-API)

An API that classifies SMS messages as spam or legitimate.

- **Problem:** Filter spam without blocking real messages.
- **Approach:** Text cleaning and lemmatization, TF-IDF features and a Naive Bayes model, with single and batch prediction endpoints.
- **Result:** **100% precision and 74% recall** for spam on 1,115 test messages. No legitimate message was flagged, but about 1 in 4 spam messages was missed.
- **Tech:** Python, scikit-learn, NLTK, FastAPI, Docker

### [Churn Classification API](https://github.com/muhammeedd1/Churn-Classification-API)

An API that estimates how likely a bank customer is to leave.

- **Problem:** Find customers at risk of leaving when only about 20% of them do.
- **Approach:** A reusable preprocessing pipeline and a tuned neural network, trained with class weights to handle the imbalance.
- **Result:** **0.866 ROC-AUC and 83.4% accuracy** on 3,000 test customers, against a 79.6% majority-class baseline. For customers who left, precision is 58.4% and recall is 64.5%.
- **Tech:** Python, TensorFlow/Keras, Keras Tuner, scikit-learn, FastAPI

### [Maintenance Triage Assistant](https://github.com/muhammeedd1/Maintenance-Triage-Assistant) (team prototype)

A prototype that uses vibration data to suggest which machines to inspect first.

- **Problem:** Turn raw vibration recordings into a prioritized list that a technician can review.
- **My role:** I built the offline Python pipeline: feature extraction (RMS, peak-to-peak, kurtosis, crest factor), healthy baselines per machine and sensor, percentile-based threshold calibration, rule-based triage (NORMAL / OBSERVE / INSPECT) and a SQLite inspection queue. Teammates built the ESP32 simulation and Node-RED dashboard.
- **Result:** The pipeline processed 6,644 signals from 11 machines. It runs on recorded data and is a prototype, not a validated fault detector.
- **Tech (my part):** Python, pandas, NumPy, SciPy, SQLite

---

<h2 align="center">Tech Stack</h2>

- **Languages:** Python
- **Machine learning:** scikit-learn, TensorFlow/Keras, Keras Tuner
- **NLP:** NLTK, TF-IDF
- **Data:** pandas, NumPy, SciPy, SQLite, Matplotlib, Seaborn
- **APIs and deployment:** FastAPI, Pydantic, Docker

---

<p align="center">
<b>Currently working on:</b> a Sentiment Analysis project<br/>
<b>Currently learning:</b> NLP and Generative AI
</p>
