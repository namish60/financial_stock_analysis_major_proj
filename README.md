# 📊 Fin-Agent AI Pro: Multi-Agent Financial Intelligence System

A sophisticated AI-powered financial analysis platform that leverages **multi-agent autonomous systems**, **LangGraph orchestration**, and **Retrieval-Augmented Generation (RAG)** to provide comprehensive stock analysis, sentiment tracking, and risk assessment.

---

## 📑 Table of Contents

1. [About the Project](#about-the-project)
2. [Problem Statement](#problem-statement)
3. [Tech Stack](#tech-stack)
4. [Project Workflow](#project-workflow)
5. [Installation & Setup](#installation--setup)
6. [Features](#features)
7. [API & Tools](#api--tools)
8. [Project Structure](#project-structure)
9. [Usage Examples](#usage-examples)
10. [Evaluation & Performance](#evaluation--performance)

---

## 🎯 About the Project

**Fin-Agent AI Pro** is an financial intelligence system designed to democratize sophisticated investment analysis. The system employs a multi-agent architecture where specialized AI agents work collaboratively to provide:

- **Real-time stock analysis** with valuation metrics and growth indicators
- **Sentiment analysis** from market-moving news and headlines
- **Risk assessment** with volatility, beta, and drawdown metrics
- **Document intelligence** via RAG for analyzing financial reports and PDFs
- **Multi-ticker comparison** for investment decision support

The system uses the **Llama 3.3 70B** language model from NVIDIA, combined with **CrewAI** for agent orchestration and **LangGraph** for workflow management, creating a robust and scalable financial analysis engine.

### Key Capabilities

✅ **Autonomous Agent System** - 4 specialized agents working in parallel  
✅ **Intent Recognition** - Fuzzy matching for query understanding  
✅ **Multi-Asset Support** - Compare multiple stocks simultaneously  
✅ **Document Analysis** - Upload PDFs, TXT, CSV files for RAG-based Q&A  
✅ **Real-time Data** - Live stock prices via Yahoo Finance & NewsAPI  
✅ **User Authentication** - Secure login with SQLite backend  
✅ **Chat History** - Persistent conversation storage  
✅ **Performance Caching** - Intelligent result caching for speed  
✅ **Semantic Evaluation** - Context-aware output quality assessment  

---

## 🔍 Problem Statement

### Challenges We Solve

**1. Information Overload**
- Investors face overwhelming amounts of financial data across multiple sources
- Manual analysis of news, fundamentals, and risk metrics is time-consuming
- Hard to synthesize insights from diverse data streams

**2. Skill Barrier**
- Comprehensive financial analysis requires expertise in multiple domains
  - Technical analysis (charts, trends)
  - Fundamental analysis (P/E ratios, cash flow)
  - Sentiment analysis (news impact)
  - Risk assessment (volatility, correlations)
- Not all investors have this specialized knowledge

**3. Decision-Making Speed**
- Markets move quickly; manual analysis is too slow for opportunities
- Need real-time synthesis of multiple analysis dimensions
- Comparative analysis across multiple stocks is complex

**4. Document Analysis**
- Financial reports, earnings calls, and company filings contain critical insights
- Extracting relevant information from long documents manually is inefficient
- No unified interface for querying document content alongside market data

### Our Solution

Fin-Agent AI Pro solves these problems by:

1. **Parallel Agent Execution** - Multiple specialized agents analyze different dimensions simultaneously
2. **Intelligent Routing** - Query intent detection routes requests to relevant agents
3. **RAG Integration** - Combines real-time data with document analysis
4. **Multi-Perspective Synthesis** - Consolidates diverse analyses into actionable insights
5. **Conversational Interface** - User-friendly Streamlit UI with conversation memory

---

## 🛠 Tech Stack

### Core AI & LLM

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **LLM** | Meta Llama 3.3 70B | - | Language model via NVIDIA API |
| **Agent Framework** | CrewAI | 1.8.1 | Multi-agent orchestration |
| **Workflow Engine** | LangGraph | 0.2.34 | Directed acyclic graph execution |
| **LLM Integration** | LangChain | 0.2.14 | Framework for LLM apps |
| **Embeddings** | Sentence Transformers | 2.7.0 | Text embeddings for RAG |
| **Vector Store** | FAISS | 1.7.4 | Efficient similarity search |

### Data & APIs

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Stock Data** | Yahoo Finance (yfinance) | Real-time & historical prices |
| **News Data** | NewsAPI | Latest headlines & sentiment |
| **Document Processing** | PyPDF Loader, Text Loader | PDF/TXT/CSV parsing |
| **Fuzzy Matching** | RapidFuzz | Intent detection & similarity |

### Frontend & UI

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Web Framework** | Streamlit | Interactive user interface |
| **Visualizations** | Plotly | Charts, trends, risk metrics |
| **Charting** | Plotly + Streamlit | Real-time price trends |

### Backend & Database

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **API Server** | FastAPI | REST endpoints |
| **Web Server** | Uvicorn | ASGI server |
| **Database** | SQLite 3 | User management & chat history |
| **Monitoring** | LangSmith | LLM trace logging |

### Data Processing

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Data Analysis** | Pandas | Data manipulation |
| **Numerical Computing** | NumPy | Mathematical operations |
| **Scientific Computing** | SciPy | Statistical analysis |
| **ML/Analytics** | Scikit-learn | Machine learning utilities |

### Environment & Utilities

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Config Management** | python-dotenv | Environment variables |
| **HTTP Client** | Requests | API calls |
| **Progress Bars** | tqdm | Progress visualization |

---

## 🔄 Project Workflow

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER INTERFACE (Streamlit)                  │
│          Chat Interface | File Upload | Results Display         │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                  QUERY PROCESSING (main.py)                     │
│  extract_tickers() → Identify NVDA, AAPL, MSFT, etc.           │
│  Intent Detection → financial/news/risk/rag keywords            │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│              LANGGRAPH ORCHESTRATION ENGINE                      │
│                                                                   │
│  ┌──────────────┐         ┌─────────────────────────────────┐   │
│  │ ORCHESTRATOR │◄────────┤  Intent → Routes Decision       │   │
│  └───┬──┬──┬──┬─┘         └─────────────────────────────────┘   │
│      │  │  │  │                                                  │
│      │  │  │  └─────────────┐                                   │
│      │  │  └───────────┐    │                                   │
│      │  └──────────┐   │    │                                   │
│      │             │   │    │                                   │
│      ▼             ▼   ▼    ▼                                    │
│  ┌────────┐  ┌────────┐ ┌────────┐ ┌────────┐                  │
│  │Financial│ │ News   │ │ Risk   │ │  RAG   │                  │
│  │ Agent   │ │ Agent  │ │ Agent  │ │ Agent  │                  │
│  └────┬───┘ └────┬───┘ └────┬───┘ └────┬───┘                  │
│       │          │          │          │                         │
│       └──────────┼──────────┼──────────┘                         │
│                  ▼          ▼                                    │
│         ┌──────────────────────────────┐                        │
│         │    Multi-Output Aggregation  │                        │
│         └──────────────────────────────┘                        │
└──────────────────────┬───────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                   EXTERNAL DATA SOURCES                          │
│   Yahoo Finance │ NewsAPI │ Document Files │ Uploaded PDFs      │
└─────────────────────────────────────────────────────────────────┘
```

### Detailed LangGraph Workflow

```mermaid
graph TD
    __start__([START]) --> orchestrator[Orchestrator Node]
    orchestrator -->|financial keyword detected| financial[Financial Agent]
    orchestrator -->|news keyword detected| news[News Agent]
    orchestrator -->|risk keyword detected| risk[Risk Agent]
    orchestrator -->|document uploaded| rag[RAG Agent]
    
    financial -->|generate report| outputs[Output Aggregation]
    news -->|sentiment analysis| outputs
    risk -->|risk metrics| outputs
    rag -->|document insights| outputs
    
    outputs --> __end__([END])
```

### Agent Interaction Flow

```
1. USER QUERY
   ↓
2. TICKER EXTRACTION
   - Parse query for company names/symbols
   - Handle multi-ticker requests (limited to 2)
   ↓
3. INTENT DETECTION (Fuzzy Matching)
   - Financial keywords → Financial Agent
   - News keywords → News Agent
   - Risk keywords → Risk Agent
   - Document path → RAG Agent
   ↓
4. CONDITIONAL ROUTING
   - Orchestrator routes to relevant agents
   - Agents execute in parallel (ThreadPoolExecutor)
   - Caching prevents redundant API calls
   ↓
5. PARALLEL EXECUTION
   - Financial Agent: Fetches stock data, analyzes metrics
   - News Agent: Retrieves headlines, performs sentiment
   - Risk Agent: Calculates volatility, beta, drawdown
   - RAG Agent: Reads document, answers questions
   ↓
6. OUTPUT AGGREGATION
   - Combine results from all agents
   - Clean markdown formatting
   - Measure latency per agent
   ↓
7. DISPLAY TO USER
   - Streamlit UI renders results
   - Store in SQLite chat history
   - Show execution metrics
```

### Technology Integration Points

```
                            NVIDIA API
                                │
                        ┌───────▼────────┐
                        │  Llama 3.3 70B │
                        └────┬───────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
            ┌───────▼────────┐  ┌────▼───────────┐
            │   CrewAI       │  │  LangGraph     │
            │  (Agents)      │  │  (Workflow)    │
            └────────┬───────┘  └────┬───────────┘
                     │                │
        ┌────────────┼────────────────┼────────────┐
        │            │                │            │
    ┌───▼──┐    ┌───▼──┐        ┌────▼───┐   ┌──▼───┐
    │ Tools │   │Tools │        │ Tools  │   │Tools │
    └───┬──┘    └───┬──┘        └────┬───┘   └──┬───┘
        │           │                │          │
    Yahoo Finance  NewsAPI  PDFLoader/TextLoader RAG
```

---

## 📦 Installation & Setup

### Prerequisites

- **Python**: 3.9 or higher
- **pip**: Python package manager
- **Virtual Environment**: Recommended (venv, conda)
- **API Keys**:
  - `NVIDIA_API_KEY` - For Llama model access
  - `NEWS_API_KEY` - For news data (free tier available)

### Step 1: Clone & Navigate to Project

```bash
# Clone the repository (if from Git)
git clone <repository-url>
cd "Major Project"

# Or navigate if already downloaded
cd c:\Users\Sanjeev\Desktop\Major\ Project
```

### Step 2: Create Virtual Environment

**Windows (PowerShell):**
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# If you get execution policy error:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

**Windows (Command Prompt):**
```bash
python -m venv venv
venv\Scripts\activate.bat
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
# Upgrade pip
python -m pip install --upgrade pip

# Install all project dependencies
pip install -r requirements.txt

# Verify installation (optional)
pip list
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root:

```bash
# .env file
NVIDIA_API_KEY=your_nvidia_api_key_here
NEWS_API_KEY=your_newsapi_key_here
OPENAI_API_KEY=your_openai_key_if_using_openai
```

**How to get API Keys:**

1. **NVIDIA API Key**:
   - Visit https://api.nvidia.com/
   - Sign up for a free account
   - Navigate to API keys section
   - Generate a new key for "NVIDIA Llama Cloud"

2. **NewsAPI Key**:
   - Visit https://newsapi.org/
   - Sign up (free tier includes 100 requests/day)
   - Copy your API key from dashboard

### Step 5: Verify Setup

```bash
# Test if all imports work
python -c "from crewai import Agent, Task, Crew; from main import run_graph; print('✅ Setup successful!')"

# Check Python version
python --version

# List installed packages
pip list
```

### Step 6: Run the Application

**Option A: Streamlit Web UI** (Recommended)
```bash
streamlit run streamlit_app.py

# The app will open at http://localhost:8501
```

**Option B: CLI Testing**
```bash
python main.py
# Import and test functions interactively
```

**Option C: Evaluation Mode**
```bash
python evaluation.py
# Runs semantic evaluation on test dataset
```

### Step 7: (Optional) Database Initialization

The database is automatically initialized, but to manually reset:

```bash
# Delete old database
rm users.db

# The database will be recreated on next app launch
```

### Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError: No module named 'crewai'` | Run `pip install -r requirements.txt` again |
| `NVIDIA_API_KEY not found` | Ensure `.env` file exists in project root |
| `Permission denied` on activate script | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned` |
| `torch` installation fails | Install CPU version: `pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu` |
| Streamlit port already in use | Run `streamlit run streamlit_app.py --server.port 8502` |

---

## ✨ Features

### 1. **Multi-Agent Analysis System**

Four specialized agents work autonomously:

- **Financial Analyst**: Valuation metrics, growth rates, price trends
- **News Analyst**: Headline tracking, sentiment analysis, market impact
- **Risk Analyst**: Volatility calculation, beta metrics, drawdown analysis
- **RAG Agent**: Document intelligence for PDFs, reports, filings

### 2. **Intelligent Query Routing**

```python
# Example: Query triggers multiple agents
"Should I buy NVDA? What's the latest news and risk?"
↓
Routes to: [financial, news, risk]
```

**Keyword Detection:**
- **Financial**: valuation, P/E ratio, revenue, earnings, fundamentals
- **News**: headlines, sentiment, latest news, announcements
- **Risk**: volatility, beta, drawdown, risky, exposure
- **RAG**: document, report, file, PDF content

### 3. **Multi-Ticker Support**

```python
"Compare NVDA and MSFT" → Analyzes both simultaneously
"What about Apple?" → Supports compound queries
```

**Limitation**: Currently limited to 2 tickers per query for API efficiency

### 4. **Real-Time Data Integration**

- **Yahoo Finance**: Stock prices, P/E ratios, market caps, 52-week highs/lows
- **NewsAPI**: Top 5 latest headlines per ticker
- **Risk Metrics**: 1-year volatility, Beta, Maximum drawdown

### 5. **Document Intelligence (RAG)**

Upload and analyze:
- 📄 PDF files (financial reports, earnings calls)
- 📝 Text files (company documents, analyses)
- 📊 CSV files (financial data, forecasts)

```python
# Example RAG query
"Based on our Q3 report, what was our cash flow?"
↓
System reads document → Extracts answer → Cites sources
```

### 6. **Performance Optimization**

- **Result Caching**: Store frequently requested analyses
- **Parallel Execution**: ThreadPoolExecutor for concurrent agent runs
- **Token Optimization**: Only essential data passed to LLM
- **Lazy Loading**: Document processing only when needed

### 7. **User Management**

- Secure login/registration with password hashing
- Per-user chat history persistence
- Session-based conversation context
- SQLite database backend

### 8. **Semantic Evaluation**

Automatic quality assessment based on:
- Presence of numerical data
- Proper formatting (tables, bullets)
- Citations and source references
- Information density

---

## 🔧 API & Tools

### Tools Available to Agents

#### 1. **fetch_stock_data(ticker: str)**
Returns current stock metrics
```json
{
  "currentPrice": 120.45,
  "marketCap": 3000000000000,
  "trailingPE": 25.3,
  "revenueGrowth": 0.15,
  "fiftyTwoWeekHigh": 135.80,
  "fiftyTwoWeekLow": 85.20,
  "currency": "USD"
}
```

#### 2. **fetch_news_and_sentiment(ticker: str)**
Returns latest headlines
```json
[
  {
    "title": "NVDA Beats Q3 Earnings",
    "description": "Nvidia reports strong quarterly earnings...",
    "source": "Bloomberg",
    "url": "https://...",
    "published_at": "2026-06-03T10:30:00Z"
  }
]
```

#### 3. **fetch_risk_metrics(ticker: str)**
Returns risk assessment
```json
{
  "volatility": 0.3845,
  "beta": 1.65,
  "max_drawdown": -0.42
}
```

#### 4. **read_uploaded_document(file_path: str)**
Reads and extracts content from files
```python
# Supports multiple files (comma-separated)
file_path = "report.pdf,analysis.txt"
```

---

## 📂 Project Structure

```
Major Project/
├── main.py                          # Core orchestration & LangGraph workflow
├── tools.py                         # Tool definitions for agents
├── streamlit_app.py                 # Streamlit web interface
├── evaluation.py                    # Semantic evaluation framework
├── db_manager.py                    # SQLite database management
├── visualize.py                     # Visualization utilities
│
├── requirements.txt                 # Python dependencies
├── .env                            # API keys (gitignore this!)
├── .env.example                    # Template for .env
│
├── test_docs_rag/                  # Sample documents for RAG testing
│   ├── apple.txt
│   ├── microsoft.txt
│   └── nvda.txt
│
├── evaluation_dataset.json         # Full evaluation test set
├── eval_dataset_demo.json          # Demo evaluation test set
│
├── output_files/                   # Generated outputs
│   ├── evaluation_results_detailed.csv
│   ├── accuracy_by_difficulty.csv
│   └── company_report.txt
│
├── users.db                        # SQLite database (auto-created)
└── README.md                       # This file!
```

### Key File Descriptions

| File | Purpose |
|------|---------|
| **main.py** | LangGraph workflow, agent orchestration, caching logic |
| **tools.py** | CrewAI tool definitions for data fetching |
| **streamlit_app.py** | Web UI with chat, file upload, visualizations |
| **evaluation.py** | Semantic quality assessment & benchmark suite |
| **db_manager.py** | User auth, chat history persistence |
| **requirements.txt** | All Python package dependencies |

---

## 💡 Usage Examples

### Example 1: Single Stock Analysis

```python
from main import run_graph

query = "Analyze NVDA's financial health and risk"
result, debug = run_graph(query, doc_path="")

print(result["outputs"])
# Output:
# ### NVDA Financial Summary
# | Metric | Value |
# |--------|-------|
# | Current Price | $120.45 |
# | PE Ratio | 25.3 |
# ...
# 
# ### Risk Assessment
# **Beta**: 1.65
# **Volatility**: 38.45%
# ...
```

### Example 2: Multi-Ticker Comparison

```python
query = "Compare NVDA and MSFT - which is safer?"
result, debug = run_graph(query, doc_path="")

# Returns side-by-side comparison with financial & risk metrics
```

### Example 3: News & Sentiment Analysis

```python
query = "What's the latest news sentiment on Apple?"
result, debug = run_graph(query, doc_path="")

# Automatically routes to News Agent
# Returns top 5 headlines + sentiment classification
```

### Example 4: Document Analysis (RAG)

```python
query = "What were the main revenue drivers mentioned in the Q3 report?"
result, debug = run_graph(
    query, 
    doc_path="/path/to/report.pdf"
)

# RAG Agent reads PDF and answers based on content
```

### Example 5: Using the Web Interface

```bash
streamlit run streamlit_app.py
# 1. Register/Login
# 2. Type query in chat
# 3. Optionally upload document
# 4. View results with charts and metrics
# 5. Access conversation history
```

---

## 📊 Evaluation & Performance

### Semantic Evaluation Framework

The system includes an automatic evaluation suite (`evaluation.py`) that:

1. **Difficulty-Based Assessment**
   - Easy: Tool-based queries (financial/news/risk)
   - Medium: Multi-agent synthesis
   - Hard: Document-based RAG queries

2. **Quality Metrics**
   - Accuracy: Does output match expected results?
   - Latency: Response time per query
   - Financial Score: Presence of metrics, structure, insights

3. **Example Metrics Output**

```csv
Difficulty,Avg_Accuracy,Avg_Latency_s,Avg_Financial_Score
easy,0.92,2.3,4.2
medium,0.87,3.1,4.0
hard,0.78,4.5,3.8
```

### Performance Benchmarks

| Metric | Value |
|--------|-------|
| **Single Agent Latency** | 2-3 seconds |
| **Multi-Agent Parallel** | 3-4 seconds |
| **RAG Query Latency** | 4-5 seconds |
| **Cache Hit Response** | <1 second |
| **Token Efficiency** | ~1000 tokens/query |

### Optimization Tips

1. **Enable Caching**: Set `USE_CACHE = True` in main.py
2. **Limit Tickers**: Keep to 1-2 tickers max for speed
3. **Batch Queries**: Multiple queries to same ticker use cache
4. **Document Size**: Keep PDFs under 50 pages for RAG performance

---

## 🎓 Learning & Development

### Extending the System

#### Add a New Agent

1. **Define the agent** in `main.py`:
```python
custom_agent = Agent(
    role="Custom Role",
    goal="Custom goal for {ticker}",
    backstory="Expert description",
    tools=[custom_tool],
    llm=llm
)
```

2. **Create a node** in the workflow:
```python
def custom_node(state: GraphState):
    # Implementation
    return {"outputs": [result]}
```

3. **Add routing** in `orchestrator_node()`:
```python
if fuzzy_contains(q, custom_keywords):
    routes.append("custom")
```

#### Add a New Tool

1. **Define the tool** in `tools.py`:
```python
@tool("custom_tool_name")
def custom_tool(param: str):
    """Tool description"""
    # Implementation
    return data
```

2. **Register with agent**:
```python
agent = Agent(tools=[custom_tool], ...)
```

### Customization Points

- **Modify Agent Prompts**: Edit task descriptions in agent nodes
- **Change LLM**: Update `llm` configuration to use different models
- **Adjust Keywords**: Modify fuzzy matching thresholds and keyword lists
- **Extend RAG**: Add different document types or retrieval strategies
- **Update UI**: Customize Streamlit interface in `streamlit_app.py`

---

## 🐛 Troubleshooting & FAQs

### Q: Why am I getting "API key not found" errors?

**A:** Make sure:
1. `.env` file exists in project root
2. Contains `NVIDIA_API_KEY=your_key` and `NEWS_API_KEY=your_key`
3. Keys are valid and have not expired
4. File permissions allow reading

### Q: The agents are responding very slowly

**A:** 
- Check API rate limits (NewsAPI: 5 calls/sec limit)
- Enable caching: `USE_CACHE = True`
- Reduce token count: Use `max_tokens=512` instead of 1024
- Check internet connection

### Q: How do I reset user database?

**A:**
```bash
rm users.db
# Streamlit will recreate on next run
```

### Q: Can I use different LLM models?

**A:** Yes, modify in `main.py`:
```python
llm = LLM(
    model="meta/llama-3.2-11b-vision-instruct",  # Different model
    api_key=os.getenv("NVIDIA_API_KEY"),
    ...
)
```

### Q: How many tickers can I analyze at once?

**A:** Currently limited to 2 per query by design (`[:2]` slice in `run_graph`). To increase:
```python
tickers = extract_tickers(query)[:3]  # Change to 3
```
⚠️ Note: More tickers = higher latency

---

## 📈 Roadmap & Future Enhancements

- [ ] Portfolio optimization analysis
- [ ] Technical indicator integration (RSI, MACD, Bollinger Bands)
- [ ] Earnings date tracking and event analysis
- [ ] Multi-model ensemble (gpt-4 + Llama comparison)
- [ ] WebSocket support for real-time updates
- [ ] Advanced RAG with citation links
- [ ] Support for crypto assets
- [ ] Mobile app (React Native)
- [ ] API rate limiting & quotas per user
- [ ] Advanced visualization dashboard

---

## 📝 License

This project is open-source. See LICENSE file for details.

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📧 Support & Contact

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing discussions for solutions
- Review evaluation_results_detailed.csv for system performance insights

---

## 🙏 Acknowledgments

- **CrewAI** - Multi-agent orchestration framework
- **LangChain** - LLM application library
- **NVIDIA** - Llama 3.3 70B model and API
- **Yahoo Finance** - Stock data provider
- **NewsAPI** - News aggregation
- **Streamlit** - Web application framework

---




