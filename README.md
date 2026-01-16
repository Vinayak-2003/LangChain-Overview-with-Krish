# LangChain & Agentic AI Curriculum

This repository contains a comprehensive guide to building Agentic applications using LangChain. Through a series of 8 Jupyter notebooks, it covers everything from basic model integration to advanced agent patterns with tools, memory, and middleware.

## 📚 Curriculum Overview

### 1. [Introduction to LangChain](./generativeAI/1_langchainIntro.ipynb)
**Goal:** specific basics of LangChain and model integration.
-   **Model Setup:** Integrating OpenAI (GPT), Google (Gemini), and Groq (Llama/Qwen) models.
-   **Usage:** Using `init_chat_model` for model initialization.
-   **Invocation:** Standard `invoke`, `batch` processing for multiple prompts, and `stream` for real-time responses.
-   **Environment:** Managing API keys via `os.environ`.

### 2. [Tools & Interfaces](./generativeAI/2_tools.ipynb)
**Goal:** Extending model capabilities with external tools.
-   **@tool Decorator:** Creating custom tools (e.g., `get_weather`, `calc`).
-   **Tool Binding:** Using `model.bind_tools` to make tools available to the LLM.
-   **Tool Execution:** Understanding how the model generates tool calls and how to execute them.

### 3. [Introduction to Agents](./generativeAI/3_agentIntro.ipynb)
**Goal:** Creating autonomous agents that use tools to solve problems.
-   **Create Agent:** Using `create_agent` to combine a model, tools, and a system prompt.
-   **Execution Loop:** How an agent iterates through "Think -> Act -> Observe" cycles.
-   **System Prompts:** Defining the agent's persona and constraints.

### 4. [Multi-Tool Agents](./generativeAI/4_multipleToolsAgent.ipynb)
**Goal:** Building sophisticated agents that orchestrate multiple tools.
-   **Parallel Tool calls:** Handling queries that require multiple actions (e.g., "Search for news AND calculate sum").
-   **Integration:** Combining search tools (like Tavily) with computational tools.
-   **Streaming:** Visualizing agent steps in real-time.

### 5. [Messages & Context](./generativeAI/5_messages.ipynb)
**Goal:** Understanding the fundamental units of LLM communication.
-   **Message Types:** `SystemMessage` (instructions), `HumanMessage` (user input), `AIMessage` (responses), `ToolMessage` (tool outputs).
-   **History Management:** Constructing conversation histories manually.

### 6. [Structured Output](./generativeAI/6_structuredOutput.ipynb)
**Goal:** Forcing the LLM to return reliable, structured data.
-   **Pydantic:** Using `BaseModel` to define rigid output schemas (validation included).
-   **TypedDict:** Lightweight schema definition for simple dict outputs.
-   **Extraction:** Using `.with_structured_output()` to get JSON-like objects directly from the model (e.g., extracting movie details, contact info).

### 7. [Agent Memory](./generativeAI/7_agentMemory.ipynb)
**Goal:** Giving agents long-term retention of conversations.
-   **Checkpointing:** Using `InMemorySaver` to persist state.
-   **Threads:** Managing separate conversation sessions using `thread_id`.
-   **Persistence:** How the agent remembers names and context across different calls.

### 8. [Middleware](./generativeAI/8_middleware.ipynb)
**Goal:** Enhancing agent reliability and managing resources.
-   **Interceptors:** wrapping agent execution with additional logic.
-   **SummarizationMiddleware:** Automatically summarizing conversation history when it gets too long to save tokens.
-   **Token Management:** Triggers for when to compress the context window.

## 🛠️ Environment Setup

To run these notebooks, ensure you have the following API keys set in your environment (or `.env` file):

```bash
OPENAI_API_KEY="sk-..."
GEMINI_API_KEY="AIza..."
GROQ_API_KEY="gsk_..."
TAVILY_API_KEY="tvly-..."
```

### Dependencies
Key libraries used in this project:
-   `langchain`
-   `langgraph`
-   `langchain-openai` / `langchain-google-genai` / `langchain-groq`
-   `pydantic`
