# AI Combat Replay Summarizer

Analyzes battle logs from Looney Tunes: World of Mayhem and provides AI-powered explanations of battle outcomes.

## Features

- **Battle Log Parser**: Extracts structured data from raw battle logs
- **Metrics Computation**: Calculates damage, healing, KOs, turn order, stat advantages
- **Database Integration**: Fetches character info (rarity, archetype, base stats, themes) from PostgreSQL
- **AI Analysis**: Uses OpenAI GPT to explain why battles were won/lost with rich context
- **Actionable Suggestions**: Provides tips for improvement based on character data

## Setup

```bash
# Navigate to dev folder
cd /Users/himanshu.dahiya/Desktop/data/dev

# Activate virtual environment (already created)
source venv/bin/activate

# Install dependencies (if not already installed)
pip install -r combat_analyzer/requirements.txt
```

## Usage

```bash
# Analyze first available battle
python analyze_battle.py

# List all available battles
python analyze_battle.py --list

# Analyze a specific battle by number
python analyze_battle.py --battle 1

# Analyze a specific file
python analyze_battle.py --file /path/to/client_battle_log_xxx.txt

# Interactive mode
python analyze_battle.py --interactive

# Show JSON summary (for debugging)
python analyze_battle.py --json

# Hide detailed metrics
python analyze_battle.py --no-metrics
```

## Project Structure

```
combat_analyzer/
├── __init__.py          # Package init
├── battle_parser.py     # Parses raw battle log text files
├── metrics.py           # Computes battle metrics
├── db_helper.py         # Database integration for character data
├── llm_analyzer.py      # OpenAI API integration
├── main.py              # CLI interface
└── requirements.txt     # Dependencies
```

## Environment Variables

Create a `.env` file in the `dev` folder with:

```
OPENAI_API=your-api-key-here

# Database connection (PostgreSQL)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=looney_tunes
DB_USER=postgres
DB_PASSWORD=your_password_here
```
