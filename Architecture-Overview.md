# Sakamoto Architecture Overview

This document explains the architecture and structure of the project, helping developers understand how the various components work together.

## High-Level Overview

Sakamoto is built using the [discord.py](https://discordpy.readthedocs.io/) library and follows a modular design pattern. The bot is structured as follows:

```
Sakamoto/
├── main.py              # Entry point and core bot class
├── extensions/          # Command modules organized by category
│   ├── core/            # Core system commands
│   └── <...>/           # Several amount of folders which represent each domain
│       └── <...>.py     # The modules themselves which are loaded upon boot
└── media/               # Static media files
```

## Core Components

### Main Bot Class (Sakamoto)

The `Sakamoto` class in `main.py` is the central component that:

1. Initializes the bot with the necessary intents
2. Sets up an HTTP session for web requests
3. Dynamically loads command modules
4. Handles events like connecting to Discord and shutting down

The bot uses `commands.AutoShardedBot` from discord.py, which automatically manages sharding for larger bot installations.

### Extension System

Commands are organized as extensions (cogs) in the `extensions/` directory, categorized by their purpose:

- `functions/core/` - Core functionality and admin commands
- `functions/<...>/` - User-facing features and utilities

Each extension follows a standard structure:
1. A class that inherits from `commands.Cog`
2. Command methods decorated with `@app_commands.command()`
3. A `setup` function that registers the cog with the bot

Example:
```python
from discord.ext import commands
from discord import app_commands, Interaction
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from main import Sakamoto

class MyCog(commands.Cog):
    def __init__(self, bot: "UiPy"):
        self.bot = bot

    @app_commands.command(
        name="mycommand",
        description="Description of my command"
    )
    async def my_command(self, interaction: Interaction):
        await interaction.response.send_message("Hello, world!")

async def setup(bot: "Sakamoto"):
    await bot.add_cog(MyCog(bot))
```

## Command Handling

Sakamoto uses Discord's slash commands system for all user interactions, which provides:
- Better user experience with command auto-completion
- Structured parameter input
- Integrated permission system

Commands are registered with Discord through the `sync` command, which can sync commands:
- Globally (takes up to an hour to propagate)
- To a specific guild (instant, good for testing)

## Event System

The bot also uses the event system from discord.py to respond to various Discord events:

- `on_ready`: Called when the bot connects to Discord
- `on_message`: Used by `redirect.py` to process links in messages

Custom events can be added by implementing the appropriate event handler in a cog.

## Dependency Management

Dependencies are managed using Pipenv, with:
- `Pipfile`: Defines required packages
- `Pipfile.lock`: Ensures consistent installations

## Deployment

Sakamoto is designed to be deployed in a Docker container, with:
- `Dockerfile`: Multi-stage build for smaller images
- `docker-compose.yml`: Simple orchestration
- `init-docker.sh`: Deployment script

This containerized approach ensures consistent execution across different environments.

## Adding New Features

To add a new feature to Sakamoto:

1. Create a new Python file in the appropriate subdirectory of `extensions/`
2. Define a cog class with your commands
3. Implement a `setup` function
4. Test locally with the guild sync command
5. When ready, sync globally

## Best Practices

When extending Sakamoto, follow these guidelines:

1. **Keep commands organized** by purpose and category
2. **Use type hints** for better code quality
3. **Follow Discord rate limits** for API calls
4. **Handle errors gracefully** and provide user feedback
5. **Document your commands** with clear descriptions
6. **Use async/await** correctly to avoid blocking the bot
7. **Leverage Discord's features** like embeds and buttons for rich interactions