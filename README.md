# Black Diamond Telegram Bot 💎

A Telegram bot written in Lua using the `tdlib` library with Redis integration.

## Features

- Group management and administration
- Custom command handling
- Redis-based data persistence
- Multi-language support

## Requirements

- Lua 5.3+
- TDLib (Telegram Database Library)
- Redis server

## Quick Start

```bash
# Install dependencies (Ubuntu/Debian)
sudo apt install lua5.3 liblua5.3-dev redis-server

# Configure settings in libs/settings.lua
# Run the bot
./launch
```

## Project Structure

```
├── Api.lua           # Telegram API wrapper
├── Bot.lua           # Main bot logic
├── Cli.lua           # Command-line interface
├── Run.lua           # Entry point
├── libs/             # Libraries (JSON, Redis, etc.)
└── tdlib.lua         # TDLib bindings
```

## License

MIT License
