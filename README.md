# Multi-Agent Manager

A comprehensive multi-agent system for AI-powered development environments, featuring intelligent code assistance, real-time collaboration, and advanced task management capabilities.

## 🚀 Overview

Multi-Agent Manager is a sophisticated system that orchestrates multiple AI agents to provide seamless development assistance. The system combines terminal-based interfaces, intelligent code analysis, and collaborative features to enhance developer productivity.

## 🏗️ Architecture

### Core Components

- **Agent Manager**: Central orchestration for AI agents
- **Chatroom System**: Real-time multi-agent communication
- **Conversation Types**: Structured data management
- **File Sharing**: Collaborative file management
- **Integrated TUI**: Terminal user interface
- **OpenRouter Integration**: AI model connectivity
- **Test Suite**: Comprehensive testing framework

### Multi-Agent System

The system features specialized agents for different development tasks:

- **Code Analysis Agent**: Analyzes code quality and structure
- **Documentation Agent**: Generates and maintains documentation
- **Testing Agent**: Creates and manages test suites
- **Refactoring Agent**: Suggests code improvements
- **Security Agent**: Identifies security vulnerabilities

## 📋 Features

### Core Features

- **Multi-Agent Orchestration**: Coordinate multiple AI agents
- **Real-time Communication**: Live agent collaboration
- **Intelligent Task Distribution**: Smart task assignment
- **Conflict Resolution**: Automated handling of conflicting suggestions
- **Context Awareness**: Deep understanding of project context

### Development Tools

- **Code Analysis**: Comprehensive code quality analysis
- **Documentation Generation**: Automatic API documentation
- **Test Generation**: Automated test creation and management
- **Refactoring Assistance**: Smart code transformation suggestions
- **Security Scanning**: Automated vulnerability detection

### User Interface

- **Terminal Interface**: Modern TUI with keyboard navigation
- **Real-time Updates**: Live feedback and progress indicators
- **Customizable Themes**: Personalized interface appearance
- **Keyboard Shortcuts**: Efficient navigation and control

## 🛠️ Installation

### Prerequisites

- Go 1.21+
- Node.js 18+ (for development tools)
- Git

### Build from Source

```bash
git clone https://github.com/cbwinslow/multi-agent-manager.git
cd multi-agent-manager
go mod init multi-agent-manager
go mod tidy
go build -o multi-agent-manager .
```

### Run the Application

```bash
./multi-agent-manager
```

## 📚 Documentation

### Core Documentation

- [USAGE_AND_PROCEDURES.md](USAGE_AND_PROCEDURES.md) - Comprehensive usage guide
- [SRS.md](SRS.md) - Software Requirements Specification
- [features.md](features.md) - Detailed feature documentation
- [development.md](development.md) - Development procedures and guidelines

### Architecture Documentation

- [CHATROOM_ARCHITECTURE.md](CHATROOM_ARCHITECTURE.md) - Chatroom system architecture
- [CHATROOM_COMPLETE.md](CHATROOM_COMPLETE.md) - Complete implementation guide
- [agents.md](agents.md) - AI agent system documentation

### Management Documentation

- [tasks.md](tasks.md) - Task management system
- [journal.md](journal.md) - Session logging and tracking
- [project_summary.md](project_summary.md) - Project overview and status

## 🔧 Configuration

### Environment Variables

```bash
export AGENT_MANAGER_CONFIG="$HOME/.agent-manager-config.yaml"
export AGENT_MANAGER_DATA_DIR="$HOME/.agent-manager-data"
export AGENT_MANAGER_LOG_LEVEL="info"
```

### Configuration File

```yaml
agent_manager:
  display:
    theme: 'default'
    animation_speed: 1.0

  agents:
    max_concurrent: 5
    timeout: '30s'

  communication:
    protocol: 'websocket'
    port: 8080
```

## 🧪 Testing

### Run Tests

```bash
go test ./...
```

### Run with Coverage

```bash
go test -cover ./...
```

### Integration Tests

```bash
go test -tags=integration ./...
```

## 🚀 Deployment

### Docker Deployment

```bash
docker build -t multi-agent-manager .
docker run -p 8080:8080 multi-agent-manager
```

### Kubernetes Deployment

```bash
kubectl apply -f k8s/
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🔗 Related Projects

- [Qwen Code](https://github.com/QwenLM/qwen-code) - AI-powered development environment
- [AI TUI](https://github.com/cbwinslow/ai-tui) - Terminal-based AI interface

## 📞 Support

For support and questions:

- Create an issue on GitHub
- Check the documentation
- Review the troubleshooting guide

---

**Multi-Agent Manager** - Intelligent collaboration for modern development teams.
