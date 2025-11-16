# CLAUDE.md - AI Assistant Guide for Sellabrate

> **Last Updated**: 2025-11-16
> **Repository**: sellabrate
> **Status**: New Project - Initial Setup

This document provides comprehensive guidance for AI assistants working on the Sellabrate codebase. It covers architecture, development workflows, coding conventions, and project-specific context.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Development Workflow](#development-workflow)
- [Coding Conventions](#coding-conventions)
- [Testing Strategy](#testing-strategy)
- [Architecture Patterns](#architecture-patterns)
- [Common Tasks](#common-tasks)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## Project Overview

**Sellabrate** - [Brief description to be added]

### Key Features
- *To be documented as features are implemented*

### Project Goals
- *To be documented*

---

## Repository Structure

```
sellabrate/
├── .git/                  # Git repository data
├── CLAUDE.md             # This file - AI assistant guide
├── README.md             # [To be created] Project documentation
├── package.json          # [To be created] Node.js dependencies
├── src/                  # [To be created] Source code
├── tests/                # [To be created] Test files
├── docs/                 # [To be created] Additional documentation
└── config/               # [To be created] Configuration files
```

**Note**: This structure will evolve as the project develops. Update this section as new directories are added.

### Key Directories

*To be documented as the project structure is established*

---

## Technology Stack

### Current Stack
*To be documented once technology choices are made*

### Recommended Stack Considerations

When setting up the project, consider documenting:
- **Frontend Framework**: React, Vue, Angular, Svelte, etc.
- **Backend Framework**: Node.js/Express, Python/Django, Ruby/Rails, etc.
- **Database**: PostgreSQL, MongoDB, MySQL, etc.
- **Build Tools**: Webpack, Vite, esbuild, etc.
- **Package Manager**: npm, yarn, pnpm
- **Testing**: Jest, Vitest, Pytest, etc.
- **Linting/Formatting**: ESLint, Prettier, Black, etc.
- **Type System**: TypeScript, Flow, Python type hints, etc.

---

## Development Workflow

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd sellabrate

# Install dependencies (once package.json exists)
# npm install
# or
# yarn install

# Start development server (to be defined)
# npm run dev
```

### Branch Strategy

- **Main Branch**: `main` or `master` - Production-ready code
- **Feature Branches**: `claude/<session-id>` - AI assistant work
- **Feature Branches**: `feature/<feature-name>` - Human developer work
- **Bugfix Branches**: `bugfix/<issue-name>`
- **Hotfix Branches**: `hotfix/<issue-name>`

### Commit Guidelines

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
- `style`: Code style changes (formatting, missing semi-colons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Example**:
```
feat(auth): add user authentication with JWT

Implement JWT-based authentication system with login,
logout, and token refresh functionality.

Closes #123
```

### Pull Request Process

1. **Create Feature Branch**: Branch from main with descriptive name
2. **Make Changes**: Implement feature/fix with tests
3. **Run Tests**: Ensure all tests pass locally
4. **Commit**: Use conventional commit messages
5. **Push**: Push to remote branch
6. **Create PR**: Open pull request with description
7. **Review**: Address review comments
8. **Merge**: Merge after approval

---

## Coding Conventions

### General Principles

1. **DRY (Don't Repeat Yourself)**: Avoid code duplication
2. **SOLID Principles**: Follow object-oriented design principles
3. **KISS (Keep It Simple, Stupid)**: Prefer simple solutions
4. **YAGNI (You Aren't Gonna Need It)**: Don't add unnecessary features
5. **Separation of Concerns**: Keep code modular and focused

### Code Style

*To be defined based on chosen technology stack*

**General Guidelines**:
- Use meaningful variable and function names
- Keep functions small and focused (single responsibility)
- Add comments for complex logic, not obvious code
- Use consistent indentation (2 or 4 spaces)
- Maximum line length: 80-120 characters
- Prefer explicit over implicit

### Naming Conventions

*To be defined based on language/framework*

**General Pattern**:
- **Files**: `kebab-case.js`, `PascalCase.tsx` (components)
- **Variables**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Classes**: `PascalCase`
- **Functions**: `camelCase`
- **Private/Internal**: Prefix with `_` or use language conventions

### File Organization

*To be defined as project structure emerges*

---

## Testing Strategy

### Testing Philosophy

- **Write tests first** (TDD) or alongside implementation
- **Aim for high coverage** (>80%) on critical paths
- **Test behavior, not implementation**
- **Keep tests simple and readable**
- **Use descriptive test names**

### Test Types

1. **Unit Tests**: Test individual functions/components in isolation
2. **Integration Tests**: Test component interactions
3. **End-to-End Tests**: Test complete user workflows
4. **Performance Tests**: Test performance characteristics

### Running Tests

```bash
# To be defined once test framework is set up
# npm test
# npm run test:watch
# npm run test:coverage
```

### Test Structure

*To be defined based on testing framework*

**Example Pattern**:
```javascript
describe('Feature/Component Name', () => {
  describe('specific functionality', () => {
    it('should do something specific', () => {
      // Arrange
      // Act
      // Assert
    });
  });
});
```

---

## Architecture Patterns

### Design Patterns

*To be documented as architectural decisions are made*

**Common Patterns to Consider**:
- **MVC/MVVM**: Model-View-Controller/Model-View-ViewModel
- **Repository Pattern**: Data access abstraction
- **Factory Pattern**: Object creation
- **Observer Pattern**: Event handling
- **Singleton Pattern**: Single instance services
- **Dependency Injection**: Loose coupling

### Data Flow

*To be documented once architecture is established*

### State Management

*To be documented if using state management library*

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement feature with tests
3. Update documentation
4. Commit changes with conventional commit message
5. Push and create pull request

### Fixing a Bug

1. Create bugfix branch: `git checkout -b bugfix/bug-description`
2. Write failing test that reproduces the bug
3. Fix the bug
4. Verify test passes
5. Commit and create pull request

### Adding Dependencies

```bash
# Add production dependency
# npm install <package-name>

# Add development dependency
# npm install -D <package-name>

# Document why the dependency is needed
```

**Dependency Guidelines**:
- Research package before adding (maintenance, security, size)
- Prefer well-maintained packages with active communities
- Avoid adding dependencies for trivial functionality
- Document usage in relevant code sections

### Database Migrations

*To be documented once database is set up*

### Environment Variables

*To be documented once configuration is established*

**General Pattern**:
```
# .env.example (check into version control)
DATABASE_URL=postgresql://localhost/sellabrate_dev
API_KEY=your_api_key_here
NODE_ENV=development

# .env (gitignored, local only)
# Copy from .env.example and fill in real values
```

---

## Deployment

### Environments

*To be documented once deployment pipeline is established*

**Typical Environments**:
- **Development**: Local development
- **Staging**: Pre-production testing
- **Production**: Live environment

### Deployment Process

*To be documented*

### Environment Configuration

*To be documented*

---

## Troubleshooting

### Common Issues

*To be documented as common issues are identified*

### Debug Techniques

1. **Use debugger**: Set breakpoints and inspect state
2. **Add logging**: Strategic console.log/debug statements
3. **Check tests**: Run relevant test suite
4. **Review logs**: Check application and error logs
5. **Isolate problem**: Reduce to minimal reproduction

### Getting Help

- Check existing documentation
- Search codebase for similar patterns
- Review related tests
- Check issue tracker for known issues
- Ask for clarification when requirements are unclear

---

## AI Assistant Specific Guidelines

### Best Practices for AI Assistants

1. **Read Before Writing**: Always read existing files before editing
2. **Understand Context**: Use Explore agent for codebase exploration
3. **Follow Conventions**: Match existing code style and patterns
4. **Test Changes**: Run tests after making changes
5. **Document Changes**: Update relevant documentation
6. **Atomic Commits**: Make focused, single-purpose commits
7. **Ask When Uncertain**: Clarify requirements before implementing
8. **Security First**: Watch for security vulnerabilities (XSS, SQL injection, etc.)

### Code Review Checklist

Before committing code, verify:

- [ ] Code follows project conventions
- [ ] No security vulnerabilities introduced
- [ ] Tests added/updated and passing
- [ ] No unnecessary dependencies added
- [ ] Documentation updated if needed
- [ ] No debugging code left in (console.log, etc.)
- [ ] Error handling is appropriate
- [ ] Edge cases considered
- [ ] Performance implications considered
- [ ] Backwards compatibility maintained (if applicable)

### Common Pitfalls to Avoid

1. **Don't create unnecessary files**: Prefer editing existing files
2. **Don't ignore test failures**: Fix or investigate before committing
3. **Don't commit secrets**: Never commit API keys, passwords, etc.
4. **Don't break existing functionality**: Run full test suite
5. **Don't use placeholder values**: Ask for real values when needed
6. **Don't over-engineer**: Keep solutions simple and maintainable

### When to Ask for Clarification

- Requirements are ambiguous or unclear
- Multiple implementation approaches are equally valid
- Breaking changes may be required
- Security implications are uncertain
- Impact on existing functionality is unclear
- Technology choice needs to be made

### Tool Usage Priorities

1. **For exploration**: Use Task tool with Explore agent
2. **For file reading**: Use Read tool, not cat
3. **For file editing**: Use Edit tool, not sed/awk
4. **For file creation**: Use Write tool (only when necessary)
5. **For searching**: Use Grep tool, not grep command
6. **For finding files**: Use Glob tool, not find command
7. **For git operations**: Use Bash tool with proper error handling

---

## Project-Specific Notes

### Domain Knowledge

*To be documented as domain-specific knowledge is established*

### Business Rules

*To be documented*

### Integration Points

*To be documented as external integrations are added*

### Known Limitations

*To be documented*

---

## Resources

### Documentation
- [Project README](./README.md) - *To be created*
- [API Documentation] - *To be added*
- [Architecture Decision Records] - *To be added*

### External Resources
- *Links to relevant documentation, tutorials, etc.*

---

## Changelog

### 2025-11-16
- Initial CLAUDE.md created
- Repository initialized
- Basic structure and guidelines established

---

## Notes for Future Updates

As the project evolves, keep this document updated with:

1. **New architectural decisions** - Document major choices and rationale
2. **New dependencies** - List and explain significant additions
3. **New patterns** - Document established coding patterns
4. **Common issues** - Add to troubleshooting section
5. **Workflow changes** - Update processes as they evolve
6. **Performance considerations** - Document optimization strategies
7. **Security practices** - Document security requirements and practices

**Remember**: This document is most valuable when kept up-to-date. Update it as the project evolves!
