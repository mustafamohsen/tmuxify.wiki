Tmuxify is a tool that helps you create customized terminal workspaces using tmux. Think of it as a way to transform your terminal into a productive environment with multiple panels arranged exactly how you want them.

## Key Features

- **Simple Configuration**: Define your workspace layouts using straightforward YAML files
- **Smart Management**: Automatically creates new workspaces or connects to existing ones
- **Flexible Design**: Arrange terminal panels in virtually any configuration
- **Works Out of the Box**: Provides sensible defaults if you don't have a configuration
- **Self-Updating**: Easily stay current with the latest version
- **Environment Variable Support**: Use shell variables in your layout commands
- **Session Export**: Export running sessions as reusable layout templates

## Installation

Before installing Tmuxify, you'll need:
- tmux
- yq (version 4 or higher)

**Standard Installation**:
```bash
sudo curl -fsSL https://raw.githubusercontent.com/mustafamohsen/tmuxify/main/tmuxify \
  -o /usr/local/bin/tmuxify && sudo chmod +x /usr/local/bin/tmuxify
```

**Installation without sudo**:
```bash
curl -fsSL https://raw.githubusercontent.com/mustafamohsen/tmuxify/main/tmuxify \
  -o ~/bin/tmuxify && chmod +x ~/bin/tmuxify
```

**Update Tmuxify**:
```bash
tmuxify --update
```

## Getting Started

To start using Tmuxify, navigate to your project directory and run:
```bash
tmuxify
```

This will either create a new workspace or connect to an existing one.

## Wiki Pages

- [[Layout System Basics](https://claude.ai/chat/Layout-System-Basics)](Layout-System-Basics) - Understanding the fundamentals
- [[Creating Custom Layouts](https://claude.ai/chat/Creating-Custom-Layouts)](Creating-Custom-Layouts) - Design your own workspace
- [[Layout Examples](https://claude.ai/chat/Layout-Examples)](Layout-Examples) - Pre-built layouts for common needs
- [[Categorized Layout Examples](https://claude.ai/chat/Categorized-Layout-Examples)](Categorized-Layout-Examples) - Browse layouts by category
- [[Tips and Troubleshooting](https://claude.ai/chat/Tips-and-Troubleshooting)](Tips-and-Troubleshooting) - Best practices and solutions