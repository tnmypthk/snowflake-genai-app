# ❄️ Avalanche GenAI Streamlit App

An AI-powered customer review analytics dashboard built with Streamlit and Snowflake Cortex. Visualize sentiment trends and chat with your data using Claude 3.5 Sonnet — all powered by Snowflake's native AI capabilities.

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://snowflake-genai-app.streamlit.app)

---

## 🚀 Features

- **Sentiment Analysis Dashboard** — Visualize average sentiment scores across all products
- **Product Filtering** — Drill down into reviews for any individual product
- **Sentiment Distribution Charts** — Understand the spread of customer sentiment
- **AI Chatbot** — Ask natural language questions about your review data, powered by Claude 3.5 Sonnet via Snowflake Cortex

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Streamlit |
| Data Warehouse | Snowflake |
| AI / LLM | Snowflake Cortex + Claude 3.5 Sonnet |
| Language | Python 3.11 |
| Deployment | Streamlit Community Cloud |

---

## 📁 Project Structure

```
snowflake-genai-app/
├── streamlit_app.py        # Main application
├── requirements.txt        # Python dependencies
├── .gitignore              # Excludes secrets and .env
└── .streamlit/
    └── secrets.toml        # Local only — never commit this!
```

---

## ⚙️ Setup & Deployment

### Prerequisites
- A Snowflake account with Cortex enabled
- A `REVIEWS_WITH_SENTIMENT` table/view in Snowflake
- A [Streamlit Community Cloud](https://share.streamlit.io) account

### Local Development

**1. Clone the repo:**
```bash
git clone https://github.com/tnmypthk/snowflake-genai-app.git
cd snowflake-genai-app
```

**2. Install dependencies:**
```bash
pip install -r requirements.txt
```

**3. Create `.streamlit/secrets.toml`:**
```toml
[connections.snowflake]
account = "your-account-identifier"
user = "your-username"
password = "your-password"
role = "your-role"
warehouse = "your-warehouse"
database = "your-database"
schema = "your-schema"
```

**4. Run the app:**
```bash
streamlit run streamlit_app.py
```

### Deploy to Streamlit Community Cloud

1. Push your code to GitHub (without `secrets.toml`)
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**
3. Select repo `tnmypthk/snowflake-genai-app`, branch `main`, file `streamlit_app.py`
4. Under **Advanced settings**, paste your Snowflake credentials in the same `secrets.toml` format
5. Click **Deploy**

---

## 💬 Example Chatbot Questions

Once deployed, try asking:

- *"Which product has the most negative reviews?"*
- *"What are the most common customer complaints?"*
- *"Is there a correlation between shipping time and sentiment score?"*
- *"What are the top 3 things we should improve based on customer feedback?"*
- *"Summarize reviews for [product name]"*

---

## 📦 Dependencies

```
streamlit[snowflake]
matplotlib
pandas
```

---

## 🔒 Security Notes

- Never commit `.env` or `.streamlit/secrets.toml` to GitHub
- Both files are excluded via `.gitignore`
- Snowflake credentials for production are managed via Streamlit Community Cloud's secrets manager

---

## 📄 License

MIT License — feel free to use and adapt this project.
