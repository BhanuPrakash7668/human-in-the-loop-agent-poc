# Human-in-the-Loop Agent POC

This repository demonstrates a simple Human-in-the-Loop (HITL) agent using LangGraph, LangChain, and OpenAI's GPT models. The agent can interact with a user, ask clarifying questions, and perform web searches based on user input.



## Features
- Human-in-the-loop workflow: The agent can ask the user for missing information.
- Web search integration: Uses TavilySearch to fetch real-time information (e.g., weather).
- Modular design with LangGraph and LangChain.
- Jupyter Notebook for easy experimentation and visualization.

## Requirements
- Python 3.11+
- Jupyter Notebook
- OpenAI API key
- TavilySearch API key
- The following Python packages:
  - langgraph
  - langchain
  - langchain_openai
  - langchain_tavily
  - python-dotenv
  - ipykernel

## Setup
1. Clone the repository:
   ```sh
   git clone https://github.com/BhanuPrakash7668/human-in-the-loop-agent-poc.git
   cd human-in-the-loop-agent-poc
   ```
2. Create and activate a virtual environment (optional but recommended):
   ```sh
   python -m venv venv
   .\venv\Scripts\activate
   ```
3. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
4. Set up your `.env` file with your OpenAI and TavilySearch API keys:
   ```env
   OPENAI_API_KEY=your-openai-key
   TAVILY_API_KEY=your-tavily-key
   ```
5. Launch Jupyter Notebook:
   ```sh
   jupyter notebook
   ```
6. Open `agent.ipynb` and follow the instructions in the notebook.

## Usage
- Run the cells in `agent.ipynb` to initialize the agent and interact with it.
- The agent will ask the user for information if needed, perform a web search, and display the results.


## Acknowledgements
- [LangChain](https://github.com/langchain-ai/langchain)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [OpenAI](https://openai.com/)
- [TavilySearch](https://tavily.com/)
