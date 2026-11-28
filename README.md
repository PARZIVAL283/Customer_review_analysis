
<!-- ===================================================== -->
<!--             CUSTOMER REVIEW ANALYSIS                  -->
<!-- ===================================================== -->

<div align="center">

  <img width="100%"
       src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:4776E6&height=230&section=header&text=Customer%20Review%20Analysis&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Sentiment%20Analysis%20%7C%20NLP%20%7C%20Customer%20Insights&descSize=16&descAlignY=60&animation=fadeIn"
       alt="Customer Review Analysis Header"/>

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=6EA8FE&center=true&vCenter=true&width=700&lines=Explore+Customer+Feedback;Discover+Sentiment+Patterns;Extract+Meaningful+Insights;Analyze+Reviews+with+Python+%26+NLP" alt="Typing Animation"/>

  <br/><br/>

  <a href="https://customerreviewanalysis-ey9r2zqqyq77bjppmvsece.streamlit.app/">
    <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-Launch_Dashboard-4B7BEC?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live Demo"/>
  </a>

  <a href="https://github.com/PARZIVAL283/Customer_review_analysis">
    <img src="https://img.shields.io/badge/⭐_SOURCE_CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
  </a>

  <br/><br/>

  ![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
  ![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
  ![NLP](https://img.shields.io/badge/NLP-Text%20Analysis-8E44AD?style=flat-square)
  ![Status](https://img.shields.io/badge/Status-Deployed-success?style=flat-square)

</div>

---

## 📌 Project Overview

**Customer Review Analysis** is a Python-based data analysis project designed to explore customer feedback through sentiment analysis, keyword extraction, and topic-oriented review exploration.

The project combines an interactive **Streamlit dashboard** with a **Jupyter Notebook** containing the underlying analysis workflow.

Users can upload their own customer-review datasets, analyze sentiment patterns, explore frequently mentioned topics, and discover positive and negative keywords through interactive visualizations.

### 🎯 Project Objectives

- Analyze customer feedback using Natural Language Processing techniques.
- Identify positive, neutral, and negative customer sentiment.
- Discover frequently discussed topics and keywords.
- Explore relationships between customer ratings and sentiment.
- Provide an interactive platform for reviewing and understanding customer feedback.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📂 CSV Upload | Upload customer-review datasets directly |
| 🔍 Automatic Column Detection | Identify likely review-text columns |
| ⚙️ Flexible Column Mapping | Map review text, rating, category, and date columns |
| 😊 Sentiment Analysis | Classify reviews as Positive, Neutral, or Negative |
| 🏷️ Topic Exploration | Filter and explore reviews by topic |
| 📊 Sentiment Visualization | Explore sentiment and rating distributions |
| 🔑 Keyword Insights | Identify frequently mentioned positive and negative keywords |
| 🔎 Review Explorer | Search and filter individual reviews |
| 📥 CSV Export | Download filtered and analyzed results |

---

## 🎬 Live Application

<div align="center">

  <a href="https://customerreviewanalysis-ey9r2zqqyq77bjppmvsece.streamlit.app/">
    <img src="https://img.shields.io/badge/OPEN_CUSTOMER_REVIEW_DASHBOARD-4B7BEC?style=for-the-badge&logo=streamlit&logoColor=white" alt="Launch Dashboard"/>
  </a>

  <p><i>Explore customer feedback through an interactive Streamlit dashboard.</i></p>

</div>

---

## 🧠 Analysis Workflow

```mermaid
flowchart TD
    A["Upload Customer Review CSV"] --> B["Dataset Validation"]
    B --> C["Automatic Column Detection"]
    C --> D["Column Mapping"]
    D --> E["Text Analysis"]
    E --> F["Sentiment Classification"]
    E --> G["Keyword Extraction"]
    E --> H["Topic Exploration"]
    F --> I["Interactive Dashboard"]
    G --> I
    H --> I
    I --> J["Filter and Explore Reviews"]
    J --> K["Download Analyzed CSV"]
```

### Dashboard Sections

| Section | Purpose |
|---|---|
| Overview | General summary of the uploaded review dataset |
| Sentiment Analysis | Explore positive, neutral, and negative sentiment |
| Topic Analysis | Examine topic frequency and topic-by-sentiment summaries |
| Customer Insights | Explore customer feedback patterns and keyword insights |
| Review Explorer | Search, filter, preview, and download analyzed reviews |

---

## 📊 Sentiment Analysis

The dashboard supports three sentiment categories:

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🟢 Positive</h3>
      <p>Reviews containing predominantly positive language.</p>
    </td>
    <td width="33%" align="center">
      <h3>🟡 Neutral</h3>
      <p>Reviews with relatively balanced or neutral language.</p>
    </td>
    <td width="33%" align="center">
      <h3>🔴 Negative</h3>
      <p>Reviews containing predominantly negative language.</p>
    </td>
  </tr>
</table>

The dashboard's built-in sentiment mode uses a lexicon-based baseline that compares predefined positive and negative word counts.

When available, existing `transformer_sentiment` or `vader_sentiment` columns in uploaded datasets are preferred over the built-in classification.

---

## 🏷️ Topic & Keyword Exploration

The project provides topic-oriented review exploration to help users understand what customers are discussing.

**Topic Analysis**
- Explore topic frequency.
- Filter reviews by topic.
- Examine topic-by-sentiment summaries.

**Keyword Insights**
- Identify frequently occurring positive keywords.
- Identify frequently occurring negative keywords.
- Explore recurring language in customer feedback.

---

## 🛠️ Technology Stack

### Programming Language

<p>
  <img src="https://skillicons.dev/icons?i=python" alt="Python"/>
</p>

### Data Analysis & Visualization

<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly"/>
</p>

### Natural Language Processing

<p>
  <img src="https://img.shields.io/badge/NLTK-154F3C?style=for-the-badge" alt="NLTK"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
</p>

### Application & Development Tools

<p>
  <img src="https://skillicons.dev/icons?i=streamlit,git,github,vscode" alt="Streamlit, Git, GitHub and VS Code"/>
</p>

---

## 📂 Project Structure

```text
Customer_review_analysis/
│
├── app.py
│
├── customer_review_analysis.ipynb
│
├── data/
│   ├── sample_reviews.csv
│   └── evaluated_reviews_stage5.csv
│
├── requirements.txt
│
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/PARZIVAL283/Customer_review_analysis.git
```

### 2. Navigate to the project directory

```bash
cd Customer_review_analysis
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Launch the dashboard

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## 📖 Using the Dashboard

1. Upload a CSV file containing customer-review text.
2. Confirm or change the automatically detected review-text column.
3. Optionally map rating, product category, and review date columns.
4. Click **Analyze Reviews**.
5. Use the sidebar to filter by sentiment, category, topic, or search text.
6. Explore the Overview, Sentiment Analysis, Topic Analysis, Customer Insights, and Review Explorer sections.
7. Download the filtered and analyzed dataset as a CSV file.

A sample dataset is available in [`data/sample_reviews.csv`](data/sample_reviews.csv).

---

## 📋 Input Dataset Format

The dashboard requires at least one text column containing customer reviews.

Commonly recognized review-text column names include:

`review_text`, `review`, `customer_review`, `comment`, `feedback`, `text`, and `body`.

Optional columns:

| Column Type | Example Column | Purpose |
|---|---|---|
| Review Text | `review_text` | Text used for analysis |
| Rating | `rating` | Rating distribution by sentiment |
| Category | `product_category` | Product-category filtering |
| Date | `review_date` | Temporal metadata and date-based exploration |

If uploaded data already contains `transformer_sentiment` or `vader_sentiment`, the dashboard prefers that column over its built-in classification.

It also recognizes `topic_label` or `topic_id` when available.

---

## 📓 Jupyter Notebook

The project includes a Jupyter Notebook for exploring the underlying analysis workflow.

**Notebook:** [`customer_review_analysis.ipynb`](customer_review_analysis.ipynb)

You can open it using:

- Jupyter Notebook
- VS Code
- Google Colab
- JupyterLab

The notebook provides an environment for examining the datasets and experimenting with the analysis workflow.

---

## 📦 Dependencies

| Library | Purpose |
|---|---|
| Streamlit | Interactive web application |
| Pandas | Data loading and manipulation |
| Plotly | Interactive data visualization |
| NLTK | Natural language processing tools |
| Transformers | Transformer-based analysis support |
| PyTorch | Deep learning framework |

Install all required packages using `requirements.txt`.

---

## ⚠️ Methodology & Limitations

The default sentiment classification method uses a simple lexicon-based baseline that compares predefined positive and negative word counts.

Although this approach is lightweight and easy to run, it has limitations:

- May struggle with negation.
- May misinterpret sarcasm.
- Can have difficulty with mixed sentiment.
- May misclassify misspellings and domain-specific language.
- Does not fully understand contextual meaning.

The dashboard is intended as a practical exploratory analysis tool rather than a production-grade sentiment classification system.

Reliable performance assessment requires labeled evaluation data, suitable metrics, and validation against an appropriate test dataset.

---

## 🔮 Future Enhancements

- [ ] Integrate a validated transformer-based sentiment classifier.
- [ ] Add sentiment evaluation metrics such as Accuracy, Precision, Recall, and F1-score.
- [ ] Improve topic modeling and topic interpretation.
- [ ] Add time-based sentiment trend analysis.
- [ ] Improve CSV validation and date handling.
- [ ] Add automated tests.
- [ ] Improve multilingual review analysis.
- [ ] Enhance dashboard accessibility and responsiveness.

---

## 👨‍💻 About the Developer

<div align="center">

  <h2>Sourodip Das Gupta</h2>

  **Computer Science & Engineering Student**

  Aspiring AI/ML Engineer | Data Science & NLP Enthusiast

  <p>
    Interested in transforming raw data into meaningful insights through Machine Learning, Natural Language Processing, and interactive data applications.
  </p>

</div>

---

## 🤝 Connect With Me

<div align="center">

  <a href="https://github.com/PARZIVAL283">
    <img src="https://img.shields.io/badge/GitHub-PARZIVAL283-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>

  <a href="https://www.linkedin.com/in/sourodip-das-gupta-3b97a62a6">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>

  <a href="mailto:sourodipdasgupta283@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>

</div>

---

<div align="center">

  <h3>⭐ If you find this project useful, consider giving it a star!</h3>

  <p><i>Turning customer feedback into meaningful insights.</i></p>

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3000&pause=1000&color=6EA8FE&center=true&vCenter=true&width=550&lines=Built+with+Python;Powered+by+Data+%26+NLP;Designed+for+Meaningful+Insights" alt="Footer Typing Animation"/>

  <br/>

  <img width="100%"
       src="https://capsule-render.vercel.app/api?type=waving&color=0:4776E6,50:243B55,100:141E30&height=120&section=footer"
       alt="Animated Footer"/>

</div>
