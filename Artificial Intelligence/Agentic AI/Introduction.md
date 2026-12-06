# Agentic AI
Agentic AI refers to artificial intelligence systems designed to act autonomously toward a high-level goal rather than simply responding to one-off prompts. Instead of waiting for step-by-step human instructions, an agentic system can reason, plan multi-step workflows, use external tools, observe the results of its actions, and self-correct until the objective is met.

![Agentic AI Workflow](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Images/Agentic-AI.png)

# How it different from standard generative AI
Traditional generative AI (like a standard chatbot) operates in a single-turn Input → Output loop: you ask a question, and it predicts a text or code response based on its training data. Agentic AI wraps a Large Language Model (LLM) in an iterative control loop, turning it into a decision-making engine.

|Feature|Standard Generative AI|Agentic AI|
|-------|----------------------|----------|
|Execution|Single-turn prompt and response|Multi-step, iterative execution loop|
|Autonomy|Requires constant human prompting|Breaks down goals and acts independently|
|Interaction|Confined to a chat or text window|Executes code, queries APIs, and edits files|
|Error Handling|Halts or hallucinates on failure|Evaluates outputs, catches errors, and retries|

# Core Architecture of an AI Agent
An agentic system typically relies on four foundational pillars working in a continuous loop (often called ReAct — Reason + Act):
  - **Planning & Reasoning:**
     The model acts as a cognitive router, decomposing a broad objective into smaller, logical subtasks.
  - **Tool Use(Function Calling):**
     Agents connect to the outside world through deterministic tools—such as web search, SQL databases, Python interpreters, shell terminals, or third-party REST APIs—to gather live data and perform real actions.
  - **Memory:**
     - Short-term memory tracks the immediate context window, tool outputs, and current task state.
     - Long-term memory uses vector databases or external storage to retain user preferences, past learnings, and domain knowledge across sessions.
  - **Reflection & Self-Correction:**
     Before finalizing a task, the agent critiques its own work—running unit tests, checking constraints, or verifying facts—and loops back to fix mistakes autonomously.

# Common Design Patterns & Multi-Agent Systems
As tasks grow more complex, developers move beyond a single agent to Multi-Agent Orchestration using frameworks like LangGraph, CrewAI, or AutoGen:

Different design patterns are
 - **Router / Supervisor Pattern:**
     A central orchestrator delegates specialized subtasks to dedicated worker agents (e.g., a Researcher Agent, a Coder Agent, and a QA Reviewer Agent).
 - **Sequential & Parallel Pipelines:**
     Agents pass structured state along a directed graph, running independent checks concurrently before merging results.
 - **Human-in-the-Loop:**
     Guardrails that pause execution to ask for human approval before high-stakes actions, such as executing financial transactions, deploying production code, or sending external emails.

# Running Large Language Model(LLM)
For any agentic system, LLMs are its brain which basically empower the agent to perform reasoning and decision making on a given task. For LLM to be active it needs huge computing resources. So there are two different options we can use to run a LLM
  - **Execute on cloud environment:**
    There are lot of cloud providers which allows users to purchase API access to LLM and create agents out of it.
    For example: openrouter.ai, Vertex AI (Google), AI Foundry(MS Azure), Bedrock(Amazon)
  
  - **Execute on standalone server:**
     - We can use Hugging Face to download LLMs on standalone server. So when such LLMs are executed the server needs to have high computing resources(GPU).
     - We can also use Ollama to download LLMs and executed them on a standalone server. To do the first download Ollama from https://ollama.com/download. Then choose a model fits for the server and execute ollama run command for starting an LLM.
        For example: If we want to execute model 'gemma4', then execute below command on server
           ```
               ollama run gemma4:e4b
           ```
       
        **Note:** ```gemma4:e4b``` is the lightweight version of Gemma4

  Read on [Working with LLM](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Working%20with%20LLM.md)
