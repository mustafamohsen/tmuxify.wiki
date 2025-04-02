Tmuxify comes with an extensive collection of pre-built layouts organized by category. These layouts are designed for specific workflows and use cases. This page provides an overview of the different categories available.

## How to Use These Layouts

You can use any of these examples directly with the `--file` option:

```bash
tmuxify --file examples/layouts/dev-backend/go-backend.yml
```

Or copy them to your project directory:

```bash
cp examples/layouts/dev-backend/go-backend.yml ./.tmuxify.yml
tmuxify
```

## Layout Categories

### CI/CD

Layouts for continuous integration and deployment workflows:
- `circleci-check.yml` - Monitor CircleCI builds and test results
- `gitlab-runner.yml` - Track GitLab pipeline and runner status
- `jenkins-monitor.yml` - Monitor Jenkins jobs and logs

### Data Science

Environments for data analysis and machine learning:
- `jupyter-research.yml` - Jupyter notebook with Python REPL
- `ml-training.yml` - Code editing, training runs, and GPU monitoring
- `spark-cluster.yml` - Spark master and worker node management

### Backend Development

Layouts optimized for server-side development:
- `go-backend.yml` - Go development environment
- `node-backend.yml` - Node.js development setup
- `python-flask.yml` - Flask application development

### Frontend Development

Layouts for client-side development:
- `general-frontend.yml` - General purpose frontend development
- `react-dev.yml` - React.js development environment
- `vue-dev.yml` - Vue.js development environment

### DevOps

Layouts for infrastructure and operations:
- `build-pipeline.yml` - CI/CD pipeline monitoring
- `container-management.yml` - Docker and Kubernetes monitoring
- `infra-automation.yml` - Ansible and Terraform workflows

### Multi-SSH

Layouts for managing multiple remote connections:
- `environment-compare.yml` - Compare development, staging, and production
- `remote-maintenance.yml` - Maintain multiple servers simultaneously
- `triple-ssh.yml` - Connect to three hosts at once

### Networking

Layouts for network management and diagnostics:
- `diag-tools.yml` - Network diagnostics with ping, traceroute, and tcpdump
- `multi-vpn.yml` - Monitor multiple VPN endpoints
- `router-config.yml` - Router configuration and log monitoring

### Security

Layouts for security operations:
- `firewall-check.yml` - Firewall rule monitoring
- `intrusion-monitor.yml` - Real-time intrusion detection
- `vulnerability-scan.yml` - Security scanning environment

### Streaming

Layouts for streaming workflows:
- `multi-platform-chat.yml` - Monitor chats from multiple platforms
- `obs-dashboard.yml` - OBS streaming control dashboard
- `stream-monitor.yml` - Stream monitoring with chat and logs

### System Monitoring

Layouts for system administration:
- `disk-monitor.yml` - Disk usage and I/O performance
- `net-monitor.yml` - Network connections and bandwidth
- `sys-resource.yml` - System resource monitoring

### Testing

Layouts for software testing:
- `integration-tests.yml` - Run and monitor integration tests
- `test-dashboard.yml` - Comprehensive test management
- `unit-tests.yml` - Environment for test-driven development

### Basic & Complex Layouts

General-purpose layouts:
- `basic-2-pane.yml` - Simple side-by-side arrangement
- `basic-3-pane.yml` - Three-pane layout
- `classic-4-pane.yml` - Classic 4-pane Tmuxify layout
- `6-pane-grid.yml` - A 2×3 grid layout
- `asymmetric.yml` - Complex asymmetric arrangement
- `nested-dev.yml` - Deeply nested development layout

## Example: Go Backend Development Layout

Here's an example of the Go backend development layout:

```yaml
# Go Backend Development Layout
# Complete environment for Go backend development

session:
  name: "go-backend"
  initial_focus: editor

layout:
  type: horizontal
  splits:
    - id: editor
      size: 70%
      command: "cd go-backend && nvim ."
    - type: vertical
      size: 30%
      splits:
        - id: run_app
          size: 50%
          command: "go run main.go"
        - id: test_app
          size: 50%
          command: "go test ./... -v"
```

This creates:

```
|------------------------------------------|
|                      |                   |
|                      |     run_app       |
|                      |   (Go server)     |
|        editor        |-------------------|
|    (Code editor)     |                   |
|                      |     test_app      |
|                      |    (Go tests)     |
|------------------------------------------|
```

Continue exploring these layouts to find the perfect setup for your workflow or use them as inspiration for creating your own custom layouts.