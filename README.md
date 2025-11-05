# PyClashBot

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)

Automated Clash Royale bot with a user-friendly GUI interface. PyClashBot automates various gameplay tasks including battles, card upgrades, and card masteries.

**Website:** [pyclashbot.app](https://pyclashbot.app)

## Features

### Battle Modes
- **Classic 1v1 Battles** - Automate 1v1 matches
- **Classic 2v2 Battles** - Automate 2v2 team battles
- **Trophy Road Battles** - Progress through trophy road

### Deck Management
- **Random Decks** - Select a random deck for battles
- **Deck Cycling** - Cycle through multiple decks automatically
- **Random Plays** - Make randomized card placements during battles

### Card Management
- **Card Masteries** - Automate card mastery progression
- **Card Upgrades** - Automatically upgrade cards when possible

### Additional Features
- **Fight Recording** - Record battle sessions for review
- **Win/Loss Tracking** - Monitor battle statistics
- **Statistics Dashboard** - Real-time stats and runtime tracking
- **Settings Persistence** - Automatically saves your configuration

## Supported Emulators

PyClashBot supports multiple Android emulators:

- **MEmu** (OpenGL/DirectX render modes)
- **BlueStacks 5** (OpenGL/DirectX/Vulkan render modes)
- **Google Play Games**

## Requirements

- **Python** 3.12.x (3.12.0 - 3.12.x)
- **uv** - Fast Python package installer ([Installation Guide](https://docs.astral.sh/uv/getting-started/installation/))
- **Make** (or equivalent like `nmake` on Windows)
- One of the supported Android emulators installed and configured

## Installation

### Prerequisites

1. Install Python 3.12.x from [python.org](https://www.python.org/downloads/)

2. Install `uv`:
   ```bash
   # On Windows (PowerShell)
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   
   # On macOS/Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

3. Install one of the supported Android emulators:
   - [MEmu](https://www.memuplay.com/)
   - [BlueStacks 5](https://www.bluestacks.com/)
   - [Google Play Games](https://play.google.com/googleplaygames)

### Clone and Setup

```bash
# Clone the repository
git clone https://github.com/pyclashbot/py-clash-bot.git
cd py-clash-bot

# Install dependencies
make setup

# Or manually with uv
uv sync
uvx pre-commit install
```

## Usage

### Running the Application

```bash
# Start the GUI application
make dev

# Or manually
uv run python pyclashbot/__main__.py

# Start with auto-start (bot starts immediately)
uv run python pyclashbot/__main__.py --start
```

### GUI Interface

1. **Select Emulator** - Choose your emulator (MEmu, BlueStacks 5, or Google Play Games)
2. **Configure Render Mode** - Select the appropriate render mode for your emulator
3. **Enable Jobs** - Select which tasks you want the bot to perform:
   - Battle modes (1v1, 2v2, Trophy Road)
   - Card management (Masteries, Upgrades)
   - Deck options (Random decks, Cycle decks)
4. **Configure Settings** - Adjust deck numbers, cycle counts, and other options
5. **Start Bot** - Click the "Start" button to begin automation
6. **Monitor Stats** - View real-time statistics in the Stats tab

### Command Line Options

```bash
# Show help
uv run python pyclashbot/__main__.py --help

# Auto-start the bot when GUI opens
uv run python pyclashbot/__main__.py --start
```

## Development

### Setup Development Environment

```bash
# Install dependencies and pre-commit hooks
make setup

# Run the application in development mode
make dev

# Run linting checks
make lint
```

### Building Windows Installer

```bash
make build-msi
```

### Available Make Commands

- `make setup` - Install project dependencies and pre-commit hooks
- `make dev` - Run the application in development mode
- `make lint` - Run all pre-commit checks on all files
- `make build-msi` - Build Windows MSI installer

For more detailed development guidelines, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Project Structure

```
py-clash-bot/
├── pyclashbot/          # Main application package
│   ├── bot/             # Bot automation logic
│   ├── detection/       # Image recognition and detection
│   ├── emulators/       # Emulator controllers
│   ├── interface/       # GUI components
│   └── utils/           # Utility functions
├── assets/              # Images and resources
├── scripts/             # Build and utility scripts
└── pyproject.toml       # Project configuration
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Setting up a development environment
- Code style and standards
- Submitting pull requests
- Reporting issues

## Support

- **Discord Community:** [Join our Discord](https://discord.gg/eXdVuHuaZv)
- **Issues:** [GitHub Issues](https://github.com/pyclashbot/py-clash-bot/issues)
- **Website:** [pyclashbot.app](https://pyclashbot.app)

## License

License information to be added.

## Authors

- **Matthew Miglio** - matthew@pyclashbot.app
- **Martin Miglio** - code@martinmiglio.dev

## Disclaimer

This bot is for educational purposes. Use at your own risk. Ensure compliance with Supercell's Terms of Service when using automation tools.

---

Made with ❤️ for the Clash Royale community

