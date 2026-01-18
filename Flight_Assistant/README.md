# ✈️ Flight AI Assistant

An AI-powered airline assistant that helps users get flight ticket prices and simulates the booking flow using LLM tool calling.

This project demonstrates how Large Language Models can interact with real Python functions to fetch data dynamically, just like real-world AI agents.

---

## 🚀 Features

- Conversational chat interface using **Gradio**
- Uses **OpenAI API** for natural language understanding
- Implements **Tool Calling (Function Calling)**
- Asks for destination city automatically
- Calls a Python function to get ticket price
- Responds with dynamic results
- Ready for integration with real booking APIs

---
WORK FLOW:
1. User asks to travel.
2. Assistant asks for destination city.
3. LLM calls a tool (`destination_city`) with structured JSON.
4. Python function returns ticket price.
5. LLM uses that result to reply naturally.

This is the foundation of modern AI agents



🛠 Tech Stack

- Python
- Gradio
- OpenAI API
- JSON Schema for tools
- Jupyter Notebook