# CLAUDE.md - AI Assistant Guide for Globerocker

> **Repository Status**: This is a newly initialized repository. This document serves as a template and will be updated as the project develops.

## Overview

This document provides comprehensive guidance for AI assistants working with the Globerocker codebase. It covers project structure, development workflows, coding conventions, and common tasks.

**Last Updated**: 2025-11-15
**Repository**: Globerocker/Globerocker
**Branch Strategy**: Feature branches with `claude/` prefix

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [Coding Conventions](#coding-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

### Purpose
*To be documented: What problem does this project solve? What are its main goals?*

### Key Features
*To be documented: List the main features and capabilities*

### Project Type
*To be documented: Is this a web application, API, library, CLI tool, etc.?*

### Target Audience
*To be documented: Who are the end users?*

---

## Repository Structure

*This section will be updated as the project structure is established.*

### Proposed Directory Structure

```
Globerocker/
├── .github/              # GitHub workflows and configuration
│   └── workflows/        # CI/CD pipelines
├── docs/                 # Documentation
├── src/                  # Source code
│   ├── components/       # Reusable components
│   ├── services/         # Business logic and services
│   ├── utils/            # Utility functions
│   └── config/           # Configuration files
├── tests/                # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── scripts/              # Build and deployment scripts
├── public/               # Static assets (if applicable)
├── .gitignore            # Git ignore patterns
├── README.md             # User-facing documentation
├── CLAUDE.md             # This file - AI assistant guide
├── CONTRIBUTING.md       # Contribution guidelines
└── package.json          # Project dependencies (if Node.js)
```

### Key Files and Their Purposes

*To be documented as files are created*

---

## Technology Stack

### Core Technologies
*To be documented: Programming languages, frameworks, libraries*

Examples to consider:
- **Frontend**: React, Vue, Angular, Svelte, etc.
- **Backend**: Node.js, Python, Go, Rust, etc.
- **Database**: PostgreSQL, MongoDB, Redis, etc.
- **Infrastructure**: Docker, Kubernetes, AWS, etc.

### Development Tools
*To be documented: Linters, formatters, bundlers, etc.*

Examples:
- **Linting**: ESLint, Pylint, etc.
- **Formatting**: Prettier, Black, etc.
- **Build Tools**: Webpack, Vite, esbuild, etc.
- **Testing**: Jest, Pytest, Vitest, etc.

### Dependencies
*To be documented: Key dependencies and their versions*

---

## Development Workflow

### Git Branching Strategy

This project uses a branch-based workflow:

1. **Main Branch**: `main` (or `master`) - production-ready code
2. **Feature Branches**: `claude/claude-md-*` - AI-assisted development
3. **Development Branches**: `develop` - integration branch (if applicable)

### Branch Naming Conventions

- Feature branches: `feature/description` or `claude/session-id`
- Bug fixes: `fix/description`
- Documentation: `docs/description`
- Refactoring: `refactor/description`

### Commit Message Guidelines

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example**:
```
feat(auth): add user authentication with JWT

Implement JWT-based authentication system with login,
logout, and token refresh capabilities.

Closes #123
```

### Pull Request Process

1. Create a feature branch
2. Make changes and commit with clear messages
3. Push to remote repository
4. Create a pull request with:
   - Clear title and description
   - Reference to related issues
   - Test results
   - Screenshots (if UI changes)
5. Address review feedback
6. Merge after approval

---

## Coding Conventions

### General Principles

1. **Readability**: Code should be self-documenting
2. **Consistency**: Follow established patterns
3. **Simplicity**: Prefer simple solutions over complex ones
4. **DRY**: Don't Repeat Yourself
5. **SOLID**: Follow SOLID principles for OOP

### Code Style

*To be documented: Specific style guidelines for the chosen language(s)*

#### Naming Conventions
- **Variables**: `camelCase` or `snake_case`
- **Functions**: `camelCase` or `snake_case`
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Files**: `kebab-case` or `PascalCase`

#### Comments
- Use comments to explain "why", not "what"
- Document complex algorithms
- Add JSDoc/docstrings for public APIs
- Keep comments up-to-date with code changes

### Error Handling

*To be documented: Error handling patterns and conventions*

### Security Best Practices

1. **Never commit secrets**: Use environment variables
2. **Validate input**: Always validate and sanitize user input
3. **Use parameterized queries**: Prevent SQL injection
4. **Implement proper authentication**: Use established libraries
5. **Keep dependencies updated**: Regular security updates
6. **Follow OWASP guidelines**: Address common vulnerabilities

---

## Testing Guidelines

### Testing Strategy

*To be documented: Testing approach and coverage requirements*

#### Test Types
1. **Unit Tests**: Test individual functions/components
2. **Integration Tests**: Test component interactions
3. **E2E Tests**: Test complete user workflows
4. **Performance Tests**: Measure and optimize performance

### Running Tests

*To be documented once test infrastructure is set up*

```bash
# Example commands (to be updated)
npm test                 # Run all tests
npm run test:unit        # Run unit tests
npm run test:integration # Run integration tests
npm run test:e2e         # Run end-to-end tests
npm run test:coverage    # Generate coverage report
```

### Test Coverage Requirements

*To be documented: Minimum coverage percentages*

---

## Common Tasks

### Initial Setup

*To be documented once project structure is established*

```bash
# Clone repository
git clone <repository-url>
cd Globerocker

# Install dependencies
# (command depends on technology stack)

# Set up environment variables
# cp .env.example .env

# Run development server
# (command to be documented)
```

### Development Tasks

*To be documented: Common development commands*

Examples:
```bash
# Start development server
# npm run dev

# Build for production
# npm run build

# Run linter
# npm run lint

# Format code
# npm run format

# Run tests
# npm test
```

### Deployment

*To be documented: Deployment process and environments*

---

## Troubleshooting

### Common Issues

*To be documented as issues are encountered and resolved*

#### Issue: [Problem Description]
**Symptoms**: [What you observe]
**Cause**: [Why it happens]
**Solution**: [How to fix it]

---

## AI Assistant Guidelines

### General Principles for AI Assistants

When working with this codebase, AI assistants should:

1. **Read Before Writing**
   - Always read existing files before modifying them
   - Understand the current implementation before suggesting changes
   - Check for existing patterns and follow them

2. **Maintain Consistency**
   - Follow established coding conventions
   - Match existing file structure and organization
   - Use consistent naming patterns

3. **Think Security First**
   - Never introduce vulnerabilities (XSS, SQL injection, etc.)
   - Validate all user inputs
   - Use secure defaults
   - Follow OWASP guidelines

4. **Test Thoroughly**
   - Write tests for new features
   - Run existing tests before committing
   - Ensure code coverage meets requirements
   - Test edge cases

5. **Document Changes**
   - Add/update comments for complex logic
   - Update relevant documentation
   - Write clear commit messages
   - Update CLAUDE.md if workflows change

### Task Workflow for AI Assistants

1. **Understand the Request**
   - Clarify ambiguous requirements
   - Identify affected components
   - Plan the implementation approach

2. **Research the Codebase**
   - Search for relevant files and functions
   - Understand existing patterns
   - Identify dependencies

3. **Plan the Implementation**
   - Use TodoWrite tool to track tasks
   - Break down complex changes
   - Identify potential risks

4. **Implement Changes**
   - Make one logical change at a time
   - Follow coding conventions
   - Write clean, readable code
   - Add appropriate tests

5. **Verify and Test**
   - Run tests to ensure nothing breaks
   - Check for edge cases
   - Verify security implications
   - Review code quality

6. **Commit and Push**
   - Write descriptive commit messages
   - Follow commit message conventions
   - Push to the correct branch
   - Create PR if needed

### Git Operations for AI Assistants

#### Branch Management
- Always work on the designated feature branch
- Never push to `main` or `master` directly
- Use branch naming: `claude/claude-md-*` or as specified

#### Commit Guidelines
- Make atomic commits (one logical change per commit)
- Write clear, descriptive commit messages
- Reference issue numbers when applicable
- Use conventional commit format

#### Push Protocol
- Always use: `git push -u origin <branch-name>`
- Branch must start with `claude/` and end with matching session ID
- Retry on network errors (up to 4 times with exponential backoff: 2s, 4s, 8s, 16s)
- Verify push success before considering task complete

### Code Review Checklist

Before committing code, verify:

- [ ] Code follows established conventions
- [ ] No security vulnerabilities introduced
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] No hardcoded secrets or credentials
- [ ] Error handling is appropriate
- [ ] Code is readable and maintainable
- [ ] Dependencies are necessary and up-to-date
- [ ] Performance is acceptable
- [ ] Edge cases are handled

### Tools and Commands

#### Preferred Tools for File Operations
- **Read files**: Use `Read` tool, not `cat`
- **Edit files**: Use `Edit` tool, not `sed`/`awk`
- **Write files**: Use `Write` tool, not `echo`/heredoc
- **Search files**: Use `Grep` or `Glob`, not `find`/`grep` commands
- **Explore code**: Use `Task` tool with `Explore` subagent

#### When to Use Task Tool
- Exploring unfamiliar codebases
- Multi-step research tasks
- Complex searches requiring multiple iterations
- Understanding project architecture

### Communication Guidelines

- Be concise and clear in responses
- Use markdown formatting for readability
- Include file paths with line numbers: `file.js:123`
- Don't use emojis unless explicitly requested
- Focus on technical accuracy over validation
- Disagree respectfully when necessary

### Updating This Document

As the project evolves, AI assistants should:

1. Update sections when new information becomes available
2. Fill in "To be documented" sections when workflows are established
3. Add new sections for project-specific guidelines
4. Keep the document current with actual practices
5. Commit updates to CLAUDE.md with clear descriptions

---

## Project Evolution Checklist

As this project develops, update this document with:

- [ ] Project overview and purpose
- [ ] Actual directory structure
- [ ] Technology stack and dependencies
- [ ] Development environment setup
- [ ] Build and deployment processes
- [ ] Testing infrastructure and commands
- [ ] Common issues and solutions
- [ ] Team-specific conventions
- [ ] Performance optimization guidelines
- [ ] CI/CD pipeline details
- [ ] Database schema and migrations
- [ ] API documentation and endpoints
- [ ] Authentication and authorization flows
- [ ] Logging and monitoring setup
- [ ] Backup and recovery procedures

---

## Resources

### Documentation
*Links to be added as documentation is created*

### External Resources
*Relevant external documentation, guides, and references*

### Team Contacts
*Contact information for project maintainers (if applicable)*

---

## Version History

| Version | Date       | Changes                                    | Author    |
|---------|------------|--------------------------------------------|-----------|
| 1.0.0   | 2025-11-15 | Initial CLAUDE.md template created         | Claude AI |

---

**Note to AI Assistants**: This is a living document. Keep it updated as the project evolves. When in doubt, ask the user for clarification rather than making assumptions about project structure or workflows.
