# Tips & Troubleshooting

This page provides helpful tips and solutions to common issues you might encounter when using Tmuxify.

## Best Practices

### Layout Design

- **Start Simple**: Begin with a basic layout and add complexity gradually
- **Use Descriptive IDs**: Give your panels meaningful names (e.g., `editor`, `server`, `tests`)
- **Maintain Balance**: Avoid making panels too small to be useful
- **Consider Your Workflow**: Design layouts that minimize the need to switch between panels

### Configuration

- **Use Percentages**: Always specify sizes as percentages (e.g., `50%`)
- **Consistent Indentation**: Use 2-space indentation in your YAML files
- **Session Naming**: Use meaningful session names that are easy to remember
- **Commands**: Use `clear` as the first command to start with a clean panel
- **Environment Variables**: Use shell variables in commands (e.g., `command: "$EDITOR ."`)
- **Command Validation**: Test complex commands in a terminal before adding them to your layout

### Session Management

- **List Sessions**: Use `tmuxify --list` to see all active sessions
- **Reuse Sessions**: Tmuxify automatically connects to existing sessions if they exist
- **Multiple Configurations**: Use the `--file` option to maintain multiple layouts
- **Export Sessions**: Use `tmuxify --export [filename]` to save a running session as a template
- **Version Compatibility**: Ensure you're using tmux 2.1 or newer for full compatibility

## Common Issues and Solutions

### Configuration Problems

**Issue**: "Error: Invalid layout type"  
**Solution**: Ensure you're using `horizontal` or `vertical` for the `type` property

**Issue**: "Warning: Invalid size"  
**Solution**: Make sure sizes are specified as percentages (e.g., `50%`)

**Issue**: "Warning: Missing 'size'"  
**Solution**: Add the `size` property to all panels except the last one in a section

### Session Issues

**Issue**: Can't create a new session  
**Solution**: Ensure tmux is installed and running

**Issue**: Session with the same name already exists  
**Solution**: This is normal - Tmuxify will connect to the existing session

**Issue**: Unable to resize panes  
**Solution**: Check your terminal size; very small terminals may have issues with percentage-based sizing

### Command Execution

**Issue**: Commands not running in panels  
**Solution**: Make sure commands are properly quoted and use the full path if necessary

**Issue**: Panel focus not set to the specified panel  
**Solution**: Ensure the `initial_focus` value matches an `id` in your layout

## Diagnosing Issues

If you encounter problems not covered here:

1. **Check Requirements**: Ensure tmux and yq (v4+) are installed and working
2. **Validate YAML**: Verify your `.tmuxify.yml` file has valid YAML syntax
3. **Try Default Layout**: Run Tmuxify without a configuration file to see if the default layout works
4. **Update Tmuxify**: Run `tmuxify --update` to get the latest version
5. **Run with Verbose Output**: Unfortunately, Tmuxify doesn't have a verbose mode yet, but you can look for warnings in the output

## Example: Fixing a Common Layout Issue

If you're seeing unbalanced panels, try adjusting your layout like this:

**Before (Problematic)**:
```yaml
layout:
  type: horizontal
  splits:
    - id: editor
      command: "nvim ."
    - id: terminal
      command: "clear"
```

**After (Fixed)**:
```yaml
layout:
  type: horizontal
  splits:
    - id: editor
      size: 60%
      command: "nvim ."
    - id: terminal
      command: "clear"
```

The addition of the `size` property helps ensure the panels are properly proportioned.

If you encounter an issue not covered here, consider [[contributing](https://github.com/mustafamohsen/tmuxify/issues)](https://github.com/mustafamohsen/tmuxify/issues) to help improve Tmuxify for everyone.