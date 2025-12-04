# AI Battle Advisor

Turn-by-turn skill recommender for Looney Tunes: World of Mayhem battles.

## Features

- **Interactive Battle Simulation**: Step through battles turn by turn
- **AI Skill Recommendations**: OpenAI-powered suggestions for best skill and target
- **Real-time Analysis**: Considers HP, buffs/debuffs, threat levels, and skill effects
- **Skill Metadata Integration**: Uses CSV data for accurate skill descriptions

## Quick Start

```bash
# Navigate to dev folder
cd /Users/himanshu.dahiya/Desktop/data/dev

# Activate virtual environment
source venv/bin/activate

# Run sample battle
python run_battle_advisor.py

# Or run with module syntax
python -m battle_advisor.main
```

## Usage

```bash
# List available battle logs
python run_battle_advisor.py --list

# Run a specific battle from logs
python run_battle_advisor.py --battle 1

# Run sample battle (default)
python run_battle_advisor.py --sample

# Run without AI (manual mode)
python run_battle_advisor.py --no-ai
```

## How It Works

### Each Turn:
1. **State Snapshot**: Captures current HP, buffs, debuffs, available skills
2. **AI Analysis**: Sends state to OpenAI for recommendation
3. **Recommendation Display**: Shows best skill + target with reasoning
4. **Player Choice**: Accept AI suggestion or choose your own action
5. **Apply Action**: Execute skill, update state, advance turn

### AI Considers:
- **Kill Priority**: Finish low HP enemies
- **Threat Assessment**: Focus high-attack enemies
- **Survival**: Defensive options when low HP
- **Crowd Control**: Value of stuns/silences
- **Cooldown Management**: Don't waste big skills on weak targets

## Project Structure

```
battle_advisor/
├── __init__.py           # Package init
├── game_state.py         # Battle state management (HP, skills, turns)
├── ai_advisor.py         # OpenAI integration for recommendations
├── battle_loader.py      # Load battles from logs or create samples
├── interactive_battle.py # Interactive CLI for turn-by-turn play
├── main.py               # Entry point with CLI arguments
└── README.md             # This file
```

## Environment Variables

Requires `.env` file with:
```
OPENAI_API=your-api-key-here
DATABASE_URL=postgresql://...  # Optional, for character data
```
