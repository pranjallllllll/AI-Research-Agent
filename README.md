# 🤖 AI Research Agent

A fully autonomous **AI-powered research assistant** built using **Python**, **LangChain**, and **LLMs**.  
This agent does more than a typical chatbot — it can **search the live internet**, gather information, analyze it, and generate clean, readable research reports.

---

## 📁 Project Structure

The project folder contains:

```
AI Research Agent.ipynb → Main project notebook
requirements.txt        → Python dependencies
.env                    → Stores local API keys (NOT uploaded to GitHub)
.gitignore              → Ensures .env stays private
.env.example            → Example of .env template for others
capital_of_nepal_report.txt           → Auto-generated report by the agent
can_we_see_light_itself_report.txt    → Auto-generated report by the agent
``` 

Only safe files are uploaded, the real API keys stay hidden.  
This is exactly how professionals handle secrets.

---

## 🌟 Features

### 🔍 **1. Real-time Web Research**
Uses:
- **DuckDuckGo Search**
- **Wikipedia API**

Instead of guessing, the agent gathers **real facts** and uses them in the final answer.

### 🤖 **2. Multi-Model Intelligence**
Supports:
- **OpenAI GPT-4o Mini**
- **Anthropic Claude (optional)**  

### 🧩 **3. Tool Calling Agent**
The agent intelligently decides when to:
- Search the web  
- Query Wikipedia  
- Save results
- Or just reason using the LLM  

### 📦 **4. Structured Output (Pydantic)**
Every response follows a strict JSON-like structure:
- `topic`
- `summary`
- `sources`
- `tools_used`

### 📝 **5. Automatic Report Generation**
Automatically saves generated reports to Google Drive, e.g.:

```
capital_of_nepal_report.txt
can_we_see_light_itself_report.txt
```

Each report has:
- Clean formatting  
- Sources  
- Tools used  
- Timestamp  

---

## 🧠 How the Agent Works

1. **You ask a question**  
2. **The Agent decides which tools to use**  
3. **It searches the internet**  
4. **The LLM analyzes and summarizes the information**  
5. **A polished research report is saved**  

Simple flow:

```
User Query
   ↓
Agent (Tool Calling)
   ↓
LLM (GPT-4o / Claude)
   ↓
Tools (DuckDuckGo / Wikipedia)
   ↓
Pydantic Structured Output
   ↓
Formatted Report (.txt)
   ↓
Saved to Drive
```

---

## 💻 Tech Stack

| Category | Tools Used |
|----------|------------|
| **LLMs** | GPT-4o (OpenAI), Claude (Anthropic) |
| **Framework** | LangChain |
| **Search Tools** | DuckDuckGo Search, Wikipedia API |
| **Parsing** | Pydantic |
| **Environment** | Google Colab + Google Drive |
| **Secrets Management** | `.env` + `.env.example` + `.gitignore` |

---

## ⚙️ Setup & Run

### 1️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 2️⃣ Setup Environment Variables

`.gitignore` ensures your real `.env` file **never gets uploaded**.

`.env.example` is correctly set up:
```
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

Users can copy it:

```bash
cp .env.example .env
```

And add their own keys.

### 3️⃣ Run the notebook
Open:
```
AI Research Agent.ipynb
```
Click **Run All**.

---

## 📄 Example Output (Saved Report)

```
=== Research Report ===
Topic: Capital of Nepal

Summary:
Kathmandu is the capital of Nepal. It is the largest city in the country and serves as the cultural and political center.

Sources:
- https://en.wikipedia.org/wiki/Kathmandu
- https://www.cia.gov/the-world-factbook/

Tools used:
DuckDuckGo_Search
```

---

## 📚 Technical Concepts Applied

- Uses **Tool-Calling Agents** (real-world AI engineering skill)
- Demonstrates **LLM orchestration**
- Shows **secure secret handling** (`.env`, `.gitignore`, `.env.example`)
- Includes **real research reports**
- Uses **web search + structured output**
- Clear notebook workflow  

---

## 🧭 Future Improvements

- Convert reports to **PDF**
- Add **Streamlit UI**  
- Add **Google Search API / News API**
- Add **conversation memory**
- Save reports in Markdown format

---