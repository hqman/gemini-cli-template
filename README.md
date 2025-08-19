# Gemini CLI Custom Commands Template

A collection of powerful custom commands for the Gemini CLI that enhance your development workflow with intelligent Git operations and planning assistance.

## 🚀 Features

- **Smart Git Commands**: Automated commit message generation with Conventional Commits format
- **Intelligent Planning**: Comprehensive feature planning with codebase analysis
- **Code Review**: Automated code review assistance
- **Implementation Planning**: Structured approach to feature development

## 📋 Available Commands

### Git Operations

#### `commit` - Smart Commit Message Generator
- **Purpose**: Creates well-formatted commit messages following Conventional Commits standard
- **Features**:
  - Analyzes staged/unstaged changes
  - Classifies change types (feat, fix, docs, refactor, etc.)
  - Generates contextual commit messages
  - Prevents shell injection in commit messages
  - Interactive approval workflow

#### `review` - Code Review Assistant
- **Purpose**: Provides intelligent code review feedback
- **Features**: Analyzes code quality, security, and best practices

### Planning & Development

#### `new` - Feature Planning Assistant
- **Purpose**: Creates comprehensive implementation plans for new features
- **Features**:
  - **Read-only analysis**: Thoroughly examines codebase without modifications
  - **Architectural understanding**: Identifies patterns, dependencies, and integration points
  - **Structured planning**: Generates detailed step-by-step implementation plans
  - **Testing strategy**: Includes validation and testing approaches
  - **Risk assessment**: Identifies potential challenges and solutions

#### `impl` - Implementation Assistant
- **Purpose**: Guides feature implementation based on existing plans

## 🛠️ Installation

1. First, clone this repository to your local machine:

```bash
git clone <repository-url> gemini-cli-template
cd gemini-cli-template
```

2. Copy the commands to your Gemini CLI directory:

```bash
cp -rvf ./commands/ ~/.gemini/commands/
```


## 📁 Project Structure

```
gemini-cli-template/
├── README.md
└── commands/
    ├── git/
    │   ├── commit.toml    # Smart commit message generator
    │   └── review.toml    # Code review assistant
    └── plan/
        ├── new.toml       # Feature planning assistant
        └── impl.toml      # Implementation guide
```


## 🤝 Contributing

Feel free to extend these commands or create new ones following the established patterns. Each command should:
- Have a clear, specific purpose
- Include comprehensive prompts
- Follow security best practices
- Provide structured, actionable output# gemini-cli-template
