# Cold Email Generator

A Jupyter notebook that uses Groq API and LangChain to generate personalized cold emails based on job postings.

## Features

- Scrapes job postings from career pages
- Extracts key information (role, experience, skills, description)
- Uses vector database (ChromaDB) to match portfolio projects
- Generates personalized cold emails using LLM

## Setup

1. Install required dependencies:
```bash
pip install langchain-groq langchain-community langchain-core chromadb pandas
```

2. Set your Groq API key as an environment variable:
```bash
# Windows PowerShell
$env:GROQ_API_KEY="your-api-key-here"

# Windows CMD
set GROQ_API_KEY=your-api-key-here

# Linux/Mac
export GROQ_API_KEY=your-api-key-here
```

3. Prepare your portfolio CSV file (`my_portfolio.csv`) with columns:
   - `Techstack`: Technologies/skills
   - `Links`: Portfolio project links

## Usage

Run the notebook cells in order. The notebook will:
1. Load a job posting from a URL
2. Extract job details
3. Match relevant portfolio projects
4. Generate a personalized cold email

## Notes

- The vectorstore directory is created automatically by ChromaDB
- Make sure to set your `GROQ_API_KEY` environment variable before running

