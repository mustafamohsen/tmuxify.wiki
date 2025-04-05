This page showcases a variety of pre-built layouts for different workflows. You can use these examples as-is or as starting points for your own custom layouts.

For a more comprehensive collection of layouts organized by category, see [[Categorized Layout Examples](https://claude.ai/chat/Categorized-Layout-Examples)](Categorized-Layout-Examples).

## Basic Layouts

### Basic 2-Pane Layout
A simple side-by-side editor and terminal:

```yaml
session:
  name: dev
  initial_focus: editor

layout:
  type: horizontal
  splits:
    - id: editor
      size: 60%
      command: "nvim ."
    - id: terminal
      size: 40%
      command: "clear && echo '✓ Ready'"
```

```
|---------------------------------|
|                 |               |
|                 |               |
|                 |               |
|     editor      |   terminal    |
|                 |               |
|                 |               |
|                 |               |
|---------------------------------|
```

### Basic 3-Pane Layout
Editor with terminal and git interface:

```yaml
session:
  name: dev3
  initial_focus: editor

layout:
  type: horizontal
  splits:
    - id: editor
      size: 60%
      command: "nvim ."
    - type: vertical
      size: 40%
      splits:
        - id: git
          size: 40%
          command: "lazygit"
        - id: terminal
          size: 60%
          command: "clear && echo '✓ Ready'"
```

```
|---------------------------------|
|                 |               |
|                 |     git       |
|                 |               |
|     editor      |---------------|
|                 |               |
|                 |   terminal    |
|                 |               |
|---------------------------------|
```

## Development Workflows

### Fullstack Development
Three columns for backend, frontend, and servers:

```yaml
session:
  name: fullstack
  initial_focus: backend

layout:
  type: horizontal
  splits:
    - id: backend
      size: 33%
      command: "cd backend && nvim ."
    - id: frontend
      size: 33%
      command: "cd frontend && nvim ."
    - type: vertical
      size: 34%
      splits:
        - id: terminal
          size: 30%
          command: "clear"
        - id: backend_server
          size: 35%
          command: "cd backend && echo 'Ready to start backend server'"
        - id: frontend_server
          size: 35%
          command: "cd frontend && echo 'Ready to start frontend server'"
```

```
|--------------------------------------------------|
|               |                |                  |
|               |                |    terminal      |
|               |                |------------------|
|    backend    |    frontend    |  backend_server  |
|               |                |------------------|
|               |                | frontend_server  |
|               |                |                  |
|--------------------------------------------------|
```

### Go Development
Specialized layout for Go development:

```yaml
session:
  name: golang
  initial_focus: editor

layout:
  type: horizontal
  splits:
    - type: vertical
      size: 75%
      splits:
        - id: editor
          size: 70%
          command: "nvim ."
        - id: terminal
          size: 30%
          command: "clear && go version"
    - type: vertical
      size: 25%
      splits:
        - id: tests
          size: 50%
          command: "echo 'Ready to run: go test ./...'"
        - id: docs
          size: 50%
          command: "echo 'Go docs ready'"
```

```
|--------------------------------------------|
|                            |               |
|                            |               |
|           editor           |    tests      |
|                            |               |
|                            |               |
|-----------------------------|--------------|
|                            |               |
|          terminal          |     docs      |
|                            |               |
|--------------------------------------------|
```

## Monitoring Layouts

### System Monitoring
Dashboard for system resources:

```yaml
session:
  name: monitor
  initial_focus: system

layout:
  type: vertical
  splits:
    - type: horizontal
      size: 50%
      splits:
        - id: system
          size: 50%
          command: "htop"
        - id: network
          size: 50%
          command: "echo 'Network stats will appear here'"
    - type: horizontal
      size: 50%
      splits:
        - id: disk
          size: 33%
          command: "df -h"
        - id: memory
          size: 33%
          command: "watch -n 2 free -m"
        - id: logs
          size: 34%
          command: "echo 'System logs will appear here'"
```

```
|-----------------------------------------------|
|                      |                        |
|       system         |        network         |
|       (htop)         |                        |
|                      |                        |
|-----------------------------------------------|
|           |             |                     |
|   disk    |   memory    |        logs         |
|           |             |                     |
|-----------------------------------------------|
```

### Log Viewer
Multi-log monitoring setup:

```yaml
session:
  name: logs
  initial_focus: command

layout:
  type: vertical
  splits:
    - id: command
      size: 20%
      command: "clear && echo 'Log viewer ready'"
    - type: horizontal
      size: 80%
      splits:
        - id: app_log
          size: 33%
          command: "echo 'Application logs'"
        - id: error_log
          size: 33%
          command: "echo 'Error logs'"
        - id: access_log
          size: 34%
          command: "echo 'Access logs'"
```

```
|-----------------------------------------------|
|                                               |
|                   command                     |
|                                               |
|-----------------------------------------------|
|             |             |                   |
|             |             |                   |
|  app_log    |  error_log  |    access_log    |
|             |             |                   |
|             |             |                   |
|             |             |                   |
|-----------------------------------------------|
```

## Using Example Layouts

To use any of these example layouts:

1. Copy the YAML content to a file named `.tmuxify.yml` in your project directory
2. Customize it to match your specific needs
3. Run `tmuxify` to create your workspace

You can also use the example layouts directly with the `--file` option:

```bash
tmuxify --file examples/layouts/golang-dev.yml
```

For more examples, check the `examples/layouts/` directory in the Tmuxify repository. This directory contains over 40 specialized layouts organized into categories such as:

- CI/CD
- Data Science
- Backend Development
- Frontend Development
- DevOps
- Networking
- Security
- System Monitoring
- And more...

Continue to [[Tips & Troubleshooting](https://github.com/mustafamohsen/tmuxify/wiki/Tips-&-Troubleshooting)](Tips-and-Troubleshooting) for best practices and solutions to common issues.