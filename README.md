# 🚀 AutoGen2 Multi-Agent Coding System

### **Engineer Agent + Code Executor Agent + Selector Router (Groq Llama-3.3-70B Powered)**

This project is a **mini but complete Agentic AI system** built using **AutoGen2**, where multiple agents collaborate to **write code, execute it, fix errors, and terminate intelligently** — just like a real engineer + execution pipeline.

It showcases how modern agentic workflows can automate programming tasks using **LLMs + local code execution + agent orchestration**.

---

## 🌟 **What This Project Does**

✔ Builds a **two-agent AutoGen2 team**:

* **Engineer Agent (LLM)** → Writes Python code
* **Code Executor Agent** → Runs Python safely inside a sandbox

- ✔ Uses **SelectorGroupChat** → Dynamic Router that chooses which agent should speak next
- ✔ Executes code **locally** using `LocalCommandLineCodeExecutor`
- ✔ Works fully with **Groq Llama-3.3-70B Versatile** as the LLM backend
- ✔ Follows real workflows: write code → execute code → fix errors → terminate
- ✔ Generates files inside a dedicated `/coding` directory
- ✔ Fully automated end-to-end flow with async streaming logs

---

# 🧠 **Project Summary**

**Goal:**
Give the engineer agent a task:

> “Create a new Python file (`my_fibonacci.py`), write code to generate 10 Fibonacci numbers, run the file, and print the output.”

The agents then:

1. Engineer writes Python code
2. Selector detects code → passes control to Executor
3. Executor runs the code
4. Output goes back to Engineer
5. Engineer confirms success → sends *TERMINATE*
6. Conversation ends

This is the basic building block behind **Agentic AI**, AI coding assistants, and autonomous tool-using systems.

---

# 🏗️ **Architecture Overview**

## 🔹 1. **Engineer Agent**

* Powered by **Groq Llama-3.3-70B**
* Writes complete Python scripts
* Adds `# filename: xyz.py` top-line
* Waits for execution results
* Debugs and re-writes code if errors appear

---

## 🔹 2. **Code Executor Agent**

* Executes Python code locally
* Isolated inside a `coding/` directory
* Sends output + errors back to Engineer

---

## 🔹 3. **SelectorGroupChat**

Acts as the “router” or “manager”:

* If message contains ```python → run CodeExecutor
* If message contains execution results → switch to Engineer
* If TERMINATE appears → stop
* At start → call Engineer

This creates a clean **turn-based multi-agent loop**.

---

# ⚙️ **Tech Stack**

| Component                        | Description                   |
| -------------------------------- | ----------------------------- |
| **AutoGen2**                     | Multi-agent framework         |
| **Groq Llama-3.3-70B**           | Super-fast LLM backend        |
| **SelectorGroupChat**            | Agent selection/orchestration |
| **LocalCommandLineCodeExecutor** | Secure Python code runner     |
| **asyncio**                      | Async streaming               |
| **dotenv**                       | Load environment variables    |

---

# 📂 Folder Structure

```
autogen2-mini-project/
│
├── main.py
├── .env
├── coding/              # Auto-created, stores generated .py files
└── requirements.txt
```

Generated code files automatically appear inside the **coding** folder.

---

# ▶️ How It Works (Step-by-Step)

1. Load API key from `.env`
2. Configure **Groq model client**
3. Create **coding/** directory
4. Initialize both agents
5. Initialize Selector router
6. Start multi-agent conversation
7. Engineer generates code
8. Executor runs it
9. Agent loop continues until success
10. Engineer sends TERMINATE
11. Script ends

---

# 📌 Example Task

The system automatically executes this request:

**“Write a Python script to generate 10 Fibonacci numbers and run it.”**

Output example:

```
--- FILES WILL BE SAVED HERE: .../coding ---

Fibonacci output:
0 1 1 2 3 5 8 13 21 34

--- Task completed! ---
```

---

# 🔥 Why This Project Is Useful

This mini-project is the foundation for:

* Building **AI coding agents**
* Automating scripting
* Creating **AutoGPT / Dev-agent style workflows**
* Understanding **agent orchestration**
* Running LLM-guided code generation in a safe environment
* Learning **AutoGen2 deeply with real examples**

You can extend this to:

* Multi-file project generation
* Debugging loops
* Data analysis workflows
* Automated testing
* RAG + coding systems
* Larger agent teams

---

# 📜 Requirements

```
python-dotenv
autogen-agentchat
autogen-ext
autogen-core
```

More detailed version in `requirements.txt`.

---

# 🚀 Running the Project

1. Add your Groq API key in `.env`:

```
GROQ_API_KEY=your_key_here
```

2. Install requirements:

```
pip install -r requirements.txt
```

3. Run the script:

```
python main.py
```

4. Watch AutoGen2 intelligently write + execute code in real time 🎯

---

# 🌈 Final Notes

This repo demonstrates **how real agentic systems think, act, execute, and self-correct** without human intervention.
A perfect small-scale example for anyone learning **CrewAI / AutoGen2 / LangGraph** or building enterprise-ready agentic AI.
