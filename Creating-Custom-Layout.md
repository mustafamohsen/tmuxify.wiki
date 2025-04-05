This guide will walk you through creating your own custom layouts with Tmuxify. You'll learn how to design complex workspace arrangements to suit your specific needs.

## Step 1: Create Your Configuration File

Start by creating a file named `.tmuxify.yml` in your project directory:

```yaml
session:
  name: my-workspace
  initial_focus: editor

layout:
  type: horizontal
  splits:
    - id: editor
      size: 60%
      command: "nvim ."
    - id: terminal
      size: 40%
      command: "clear"
```

## Step 2: Understanding Nested Layouts

To create more complex layouts, you can use nested splits. Instead of defining a simple panel with an `id`, you can define another layout section with its own `type` and `splits`:

```yaml
layout:
  type: horizontal
  splits:
    - id: editor
      size: 60%
      command: "nvim ."
    - type: vertical        # Nested layout section
      size: 40%
      splits:
        - id: git
          size: 40%
          command: "lazygit"
        - id: terminal
          size: 60%
          command: "clear"
```

This creates:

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

## Step 3: Sizing Panels

The `size` property defines how much space a panel takes:

- For horizontal splits, size controls the width
- For vertical splits, size controls the height
- Always use percentages (e.g., `50%`)
- The last panel in a section can omit the size (it will take the remaining space)

## Step 4: Setting Initial Focus

Use the `initial_focus` property to specify which panel should be selected when your session starts:

```yaml
session:
  name: my-workspace
  initial_focus: terminal  # Focus the terminal panel on startup
```

Make sure the value matches an `id` defined in your layout.

## Step 5: Adding Commands

The `command` property lets you specify what should run when a panel is created:

```yaml
- id: tests
  size: 30%
  command: "npm test -- --watch"  # Start running tests automatically
```

You can use any command that you would normally type in your terminal.

### Using Environment Variables

Tmuxify supports environment variables in commands, which can make your layouts more flexible:

```yaml
- id: editor
  size: 60%
  command: "$EDITOR ."  # Uses your preferred editor
```

```yaml
- id: project
  size: 50%
  command: "cd ${PROJECT_DIR} && ls -la"  # Uses PROJECT_DIR environment variable
```

This allows you to create layouts that adapt to different environments or user preferences.

## Example: 3-Column Development Layout

Here's an example of a more advanced layout with three columns:

```yaml
session:
  name: dev3
  initial_focus: editor

layout:
  type: horizontal
  splits:
    - id: editor
      size: 50%
      command: "nvim ."
    - id: preview
      size: 25%
      command: "npm start"
    - type: vertical
      size: 25%
      splits:
        - id: git
          size: 50%
          command: "lazygit"
        - id: terminal
          size: 50%
          command: "clear"
```

This creates:

```
|--------------------------------------------------|
|                |                |                 |
|                |                |      git        |
|                |                |-----------------|
|     editor     |    preview     |                 |
|                |                |    terminal     |
|                |                |                 |
|--------------------------------------------------|
```

Continue to [[Layout Examples](https://github.com/mustafamohsen/tmuxify/wiki/Layout-Examples)](Layout-Examples) to see more pre-built layouts for different workflows.