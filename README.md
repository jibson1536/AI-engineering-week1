# AI Engineering Week 1

Learning and building with the OpenAI API as part of my 3-month AI Engineering specialization.

## Projects

### 1. First API Call (`ai_engineering_week1.ipynb`)
- First successful OpenAI API call
- Experiments with temperature, system prompts, and few-shot prompting
- Explored how changing roles and parameters affects model behaviour

### 2. Topic Report Generator (`topic_report_generator.ipynb`)
- Generates structured reports on any topic using GPT-3.5-turbo
- Uses system prompts to enforce consistent output format
- Demonstrates prompt engineering for structured output generation

## Tech Stack
- Python 3.13
- OpenAI API (GPT-3.5-turbo)
- python-dotenv
- Jupyter Notebooks

## Setup
```bash
# Clone the repo
git clone https://github.com/jibson1536/ai-engineering-week1.git

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install openai python-dotenv jupyter

# Add your API key
echo "OPENAI_API_KEY=your-key-here" > .env

# Run notebooks
jupyter notebook
```

## Key Concepts Learned
- OpenAI API structure and authentication
- Zero-shot, one-shot, and few-shot prompting
- System vs user vs assistant roles
- Temperature and token control
- Structured output via prompt engineering