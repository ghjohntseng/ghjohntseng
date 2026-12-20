<img align="right" alt="Developer at work" src="https://github.com/abhisheknaiidu/abhisheknaiidu/blob/master/code.gif?raw=true" width="360" />

## Hi, I'm John 👋

I'm **Chun-chieh (John) Tseng**, a data and business intelligence engineer. I was most recently a **Senior Business Intelligence Engineer at Equitable**, and I studied statistics at **Columbia University**.

I like building things end to end: from the data pipeline and the statistics underneath, to the dashboard or app that people actually use.

<p align="left">
  <a href="https://www.linkedin.com/in/chunchieh-t/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/ghjohntseng"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

<br clear="right"/>

### 🛠️ Skills

**Data & BI**<br/>
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
<img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>

**Analytics & ML**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>

**Apps & tooling**<br/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>

---

### ⭐ Featured projects

| Project | What it is | Stack |
|---|---|---|
| 🚇 [**Metro Commute Map**](https://ghjohntseng.github.io/metro-isochrone/) | See where the metro takes you in 15 / 30 / 45 / 60 minutes in Shanghai, Beijing, Guangzhou, Shenzhen and Hangzhou, or find where a couple should live given two workplaces. [Try it live](https://ghjohntseng.github.io/metro-isochrone/) | JavaScript, Leaflet, Dijkstra, probability modeling |
| 💸 [**Rich Hands**](https://github.com/ghjohntseng/rich-hands) | A satisfying money-counting toy: flick bills in four currencies, build combos, unlock achievements, and go wild in the full-screen "club" mode. [Play it](https://claude.ai/artifact/UPXzP4Pw48KNu2YBgHUhdp) | HTML, SVG, Web Audio |
| 🕵️ [**Unusual Options Flow Analyzer**](https://ghjohntseng.github.io/Unusual_flow_database_dashboard/) | Automated daily pipeline that pulls US options chains, flags unusual activity (ΔOI, premium, IV change) and publishes a live dashboard. | Python, SQLAlchemy, APScheduler, Polygon.io, Streamlit |

<details>
<summary><b>🚇 More on the Metro Commute Map</b></summary>
<br/>

A city-agnostic engine where each city is a data folder (network, headways, transfers, districts) loaded on demand. Network data comes from AMap's subway map; segment running times are matched from first/last-train timetables (61–94% of segments, depending on the city) and the rest estimated from each line's average speed, with hand-checked corrections for express lines. Every route comes with a full travel-time distribution (mean, median, 90th percentile).

- **🌆 City picker:** a game-console style home screen with original City Pop illustrations of each city, drawn entirely in SVG.
- **👫 Two-person home search:** step-by-step guide, real addresses or map taps, and the area where both commutes fit highlighted on the map.
- **🌏 Features:** five languages (Simplified and Traditional Chinese via OpenCC, English, Japanese, Korean), light / dark / neon themes, browse by district, "where am I", phone and desktop layouts.

It grew out of the [Shanghai Metro Isochrone](https://ghjohntseng.github.io/shanghai-metro-isochrone/): all 416 Shanghai stations with per-platform transfer walks, and each route's travel-time distribution computed exactly by convolving uniform waits (validated against a 200,000-run Monte Carlo simulation). [Demo video](https://ghjohntseng.github.io/shanghai-metro-isochrone/media/demo.mp4)

</details>

### 🧰 Other projects

- 📱 [**BillBuddy**](https://github.com/ghjohntseng/BillBuddy): React Native + Expo app for splitting bills across trips and roommates, with multiple currencies.
- 📊 [**Stock Technical Chart CLI**](https://github.com/ghjohntseng/stock-tech-analyzer): Python + Matplotlib K-line charts with RSI, MACD, breakout arrows and price channels.
- 📈 [**TSLA Pattern Recognition**](https://github.com/ghjohntseng/TSLA-Stock-Anaylsis): detects support/resistance and symmetrical triangles, suggests breakout trades, with backtesting.

<details>
<summary><b>📇 Data science and ML notebooks</b></summary>
<br/>

**Machine learning**
- [🏦 Credit Card Fraud Transaction Detection](https://github.com/ghjohntseng/Credit-Card-Fraud-Transaction/blob/main/Credit%20Card%20Fraud%20Transaction%20report.pdf)
- [💳 Customer Credit Risk Prediction](https://github.com/ghjohntseng/Customer_Credit_Risk_Prediction/blob/main/Customer_Credit_Risk_Prediction.ipynb)
- [📲 Telco Customer Churn Segmentation and Prediction](https://github.com/ghjohntseng/Telco-Customers-Churn-Segmentation-and-Prediction/blob/main/Telco%20Customers%20Churn%20Segmentation%20and%20Prediction.ipynb)
- [🧑‍💼 Candidate Resume Filtering with KNN](https://github.com/ghjohntseng/Candidate-Resume-Filtering-using-KNN-Classifier/blob/main/Candidate_Resume_Filtering_using_KNN_Classifier.ipynb)

**Natural language processing**
- [🥘 Restaurant Recommendation System](https://github.com/ghjohntseng/Restaurant-Recommendation-System/blob/main/Restaurant_recommendation_system_ds.ipynb)
- [🥘 Sentiment Analysis and EDA of Restaurant Reviews](https://github.com/ghjohntseng/Restaurant-Recommendation-System/blob/main/Restaurant_Recommendation_System.ipynb)
- [🧠 Neural Machine Translation, Chinese to English](https://github.com/ghjohntseng/Neural-Translation-Machine-from-ZH-to-EN/blob/main/NMT_Microblog_ZH_to_EN_Bi_GRU_%2B_Attention_%2B_Fasttext_word_embedding_%2B_k_Beam_search_%2B_BLEU_score_40_epochs.ipynb)

**Study notebooks**
- [📓 Statistical Machine Learning](https://github.com/ghjohntseng/Statistical-Machine-Learning-Notebook)
- [📓 Sequences, Time Series and Prediction](https://github.com/ghjohntseng/Time-Series-Analysis-in-Python)

</details>

<p align="left"><img src="https://komarev.com/ghpvc/?username=ghjohntseng&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" /></p>
