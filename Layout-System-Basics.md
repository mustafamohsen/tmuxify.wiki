Tmuxify layouts define how your terminal workspace is organized. This page covers the fundamental concepts of the layout system.

## Understanding Split Types

Tmuxify supports two primary ways to divide your terminal screen:

- **Horizontal Split**: Divides the screen with panels side by side
- **Vertical Split**: Divides the screen with panels stacked top to bottom

```
Horizontal Split:          Vertical Split:
+-------+-------+         +-------------+
|       |       |         |             |
|   A   |   B   |         |      A      |
|       |       |         |             |
+-------+-------+         +-------------+
                          |             |
                          |      B      |
                          |             |
                          +-------------+
```

## Basic Layout Configuration

Layouts are defined in a YAML file named `.tmuxify.yml` in your project directory. Here's a simple example:

```yaml
session:
  name: my-project            # Optional: Uses directory name if omitted
  initial_focus: editor       # Optional: Focus this pane on startup

layout:
  type: horizontal            # horizontal (side-by-side) or vertical (top/bottom)
  splits:
    - id: editor              # Unique identifier for this pane
      size: 60%               # Percentage of available space
      command: "nvim ."       # Command to run in this pane
    - id: terminal
      size: 40%
      command: "clear"        # Command to run when creating the pane
```

This creates a simple layout with two side-by-side panels:

```
|-----------------------------------|
|                 |                 |
|                 |                 |
|                 |                 |
|     editor      |    terminal     |
|      (60%)      |     (40%)       |
|                 |                 |
|                 |                 |
|-----------------------------------|
```

## Key Components of a Layout

1. **Session Settings**:
   - `name`: What to call your tmux session (optional)
   - `initial_focus`: Which panel to select when starting (optional)

2. **Layout Structure**:
   - `type`: How to split the screen (horizontal or vertical)
   - `splits`: List of panels to create

3. **Panel Properties**:
   - `id`: Unique name for the panel (used for focusing)
   - `size`: How much space the panel should take (as a percentage)
   - `command`: What command to run when the panel is created

## Using the Default Layout

If you don't create a `.tmuxify.yml` file, Tmuxify will use a default 4-panel layout:

```
|------------------------------------------------|
|                   |         assistant          |
|                   |----------------------------|
|      editor       |     git     |   terminal   |
|                   |             |              |
|------------------------------------------------|
```

This gives you a code editor, an assistant panel, a git panel, and a terminal panel.

## Exporting Layouts

If you've manually created a tmux session that you like, you can export it as a Tmuxify layout:

```bash
# While inside a tmux session
tmuxify --export my-layout.yml
```

This creates a YAML file that you can use as a starting point for a custom layout. Note that the exported layout will be a simplified representation that you may want to refine further.

Continue to [[Creating Custom Layouts](https://github.com/mustafamohsen/tmuxify/wiki/Creating-Custom-Layout)](Creating-Custom-Layouts) to learn how to design more complex workspace arrangements.