Rather than being just a single simple chatbot, this repository acts as a comprehensive collection of different chatbot architectures, scaling from a basic conversational agent to an advanced, multi-tool assistant.

Here is a breakdown of what this project does and the features it includes:

Core Capabilities
1. Multi-Threaded Persistent Memory
The project allows users to have multiple, separate chat conversations (threads). By using an SQLite database to save the chat state, users can start a new chat, switch back to previous conversations from a sidebar, and continue right where they left off without losing context.

2. Tool Calling and Web Search
The chatbot is equipped with specific tools that allow it to interact with the outside world, rather than just relying on its internal knowledge:

Web Search: It uses DuckDuckGo to browse the internet for up-to-date information.

Stock Prices: It has a custom tool built with the Alpha Vantage API to fetch real-time stock market data for specific ticker symbols.

Calculator: It includes a custom math tool to perform accurate arithmetic operations, bypassing the standard math errors LLMs sometimes make.

3. Document Analysis (RAG - Retrieval-Augmented Generation)
One of the major features is a PDF interaction mode. A user can upload a PDF document directly through the sidebar. The system reads the document, splits it into chunks, and saves it in a vector database (FAISS). The user can then ask the chatbot specific questions about the document, and the bot will pull exact context from the PDF to answer.

4. Model Context Protocol (MCP) Integration
The project includes a highly advanced backend that connects to external "MCP Servers." This allows the chatbot to communicate with entirely separate backend services, such as a dedicated math server or an expense-tracking server, demonstrating how to build scalable, enterprise-grade AI agents that can securely trigger external actions.

Technical Architecture
The codebase is highly modular, split clearly between frontend and backend scripts:

The Backends (langgraph_*.py): These handle the brain of the chatbot. There are different backend versions ranging from simple memory (langgraph_backend.py), to tool-enabled (langgraph_tool_backend.py), to PDF document processing (langraph_rag_backend.py), to external server integrations (langgraph_mcp_backend.py). They rely on LangChain, LangGraph, and models from both OpenAI and Google Gemini.

The Frontends (streamlit_*.py): These are the user interfaces. They correspond directly to the different backends, providing the chat interface, handling user inputs, rendering streaming text responses, and showing status indicators when the AI is "thinking" or "using a tool."

In short, this is a sophisticated toolkit for building an intelligent AI assistant. It demonstrates how to take a standard language model and give it long-term memory, access to live web data, the ability to read private documents, and the capacity to run external code.
