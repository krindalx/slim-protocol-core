# Contributing to SLIM Protocol

First off, thank you for considering contributing to SLIM Protocol! It's people like you that make SLIM Protocol such a great tool.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Process](#development-process)
- [Style Guidelines](#style-guidelines)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

### Prerequisites

- Node.js >= 18.0.0
- npm or yarn
- Git

### Setting Up Your Development Environment

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/slim-protocol-core.git
   cd slim-protocol-core
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Create a branch for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### Building

```bash
npm run build
```

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- Use a clear and descriptive title
- Describe the exact steps to reproduce the problem
- Provide specific examples (code snippets)
- Describe the behavior you observed and what you expected
- Include your environment details (Node.js version, OS, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- Use a clear and descriptive title
- Provide a detailed description of the suggested enhancement
- Explain why this enhancement would be useful
- List any alternative solutions you've considered

### Pull Requests

1. Follow the [style guidelines](#style-guidelines)
2. Include tests for new functionality
3. Update documentation as needed
4. Ensure all tests pass
5. Follow the [commit message guidelines](#commit-messages)

## Development Process

### Project Structure

```
slim-protocol-core/
├── src/                    # Source code
│   ├── encoder.ts          # Encoding logic
│   ├── decoder.ts          # Decoding logic
│   ├── schema.ts           # Schema utilities
│   ├── streaming.ts        # Streaming API
│   ├── utils.ts            # Utility functions
│   └── index.ts            # Public API exports
├── tests/                  # Test files
├── benchmarks/             # Performance benchmarks
├── docs/                   # Documentation
└── dist/                   # Built output (generated)
```

### Testing

We aim for high test coverage. Please include tests for:

- New features
- Bug fixes
- Edge cases
- Error handling

### Benchmarks

If your changes affect performance, please run benchmarks:

```bash
npm run benchmark
```

## Style Guidelines

### TypeScript Style

- Use TypeScript for all source code
- Enable strict mode
- Use explicit types for function parameters and return values
- Avoid `any` type when possible

### Code Formatting

- Use 2 spaces for indentation
- Use single quotes for strings
- Add trailing commas in multi-line arrays/objects
- Maximum line length: 100 characters

### Linting

Run the linter before committing:

```bash
npm run lint

# Auto-fix issues
npm run lint:fix
```

## Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code changes that neither fix bugs nor add features
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Examples

```
feat(encoder): add support for BigInt serialization

fix(decoder): handle empty arrays correctly

docs: update API reference

test(streaming): add tests for chunked encoding
```

## Pull Request Process

1. **Update Documentation**: If you're adding or changing functionality, update the README and any relevant documentation.

2. **Add Tests**: Include tests for your changes.

3. **Run All Checks**:
   ```bash
   npm run lint
   npm run typecheck
   npm test
   npm run build
   ```

4. **Create Pull Request**: Use the PR template and fill in all sections.

5. **Code Review**: Address any feedback from reviewers.

6. **Merge**: Once approved, your PR will be merged by a maintainer.

## Questions?

Feel free to open an issue with the "question" label or start a discussion in the GitHub Discussions tab.

Thank you for contributing!
