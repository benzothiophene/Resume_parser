# Resume Parser Evaluation

This repository contains experiments on parsing resumes with LLMs and evaluating extracted information against ground truth labels.

## Repository Structure
- `Resumes/` — folder containing sample resumes (.pdf or .docx format).  
- `ground_truths.jsonl` — gold labels for evaluation.  
- `Resume_parser_dev.ipynb` — main notebook for parsing resumes and running evaluation.  
- `requirements.txt` — Python dependencies for reproducibility.
- `.env_example` — template for .env file that stores the API keys. Copy it to .env and replace the placeholders with your own keys. 

## Setup Instructions

1. Clone this repository:
   ```bash
   git clone https://github.com/benzothiophene/Resume_parser.git
   cd Resume_parser
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   # On Windows PowerShell: .venv\Scripts\activate.ps1
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Copy `.env_example` to `.env` and update it with your API keys:
   ```bash
   cp .env_example .env
   ```
   Then edit the .env to include your real keys
   ```
   OPENAI_API_KEY=your_openai_key_here GOOGLE_API_KEY=your_google_key_here ANTHROPIC_API_KEY=your_anthropic_key_here
   ```
5. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
6. Open and run `Resume_parser_dev.ipynb` to parse resumes and evaluate outputs.

## Results

- In evaluation, Gemini-2.5-flash showed the best skill extraction performance, achieving 0.89 precision and 0.91 recall.
- All models extracted names and emails correctly.
- Advanced models tended to extract skills beyond the Skills section, which can be useful for implicit skill detection but reduces precision when only explicit skills are desired.

