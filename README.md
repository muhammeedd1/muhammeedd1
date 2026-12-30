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

### [Maintenance Triage Assistant](https://github.com/muhammeedd1/Maintenance-Triage-Assistant)

My Samsung Innovation Campus graduation project: a machine-monitoring prototype that uses vibration data to show technicians which machine to inspect first. I led the work in a team of four.

- **Pipeline:** Extracts vibration features from 6,644 signals across 11 machines, compares them with healthy baselines and classifies each one as NORMAL, OBSERVE or INSPECT.
- **IoT demo:** A simulated ESP32 replays recorded data over MQTT to a Node-RED dashboard with inspection tickets, acknowledgment and event logs.
- **Tech:** Python, pandas, NumPy, SciPy, SQLite, MicroPython, ESP32 (Wokwi), MQTT, Node-RED

---

<h2 align="center">Tech Stack</h2>

- **Languages:** Python
- **Machine learning:** scikit-learn, TensorFlow/Keras, Keras Tuner
- **NLP:** NLTK, TF-IDF
- **Data:** pandas, NumPy, SciPy, SQLite, Matplotlib, Seaborn
- **APIs and deployment:** FastAPI, Pydantic, Docker
- **IoT:** ESP32 (Wokwi), MicroPython, MQTT, Node-RED

---

<p align="center">
<b>Currently working on:</b> a Sentiment Analysis project<br/>
<b>Currently learning:</b> NLP and Generative AI
</p>
