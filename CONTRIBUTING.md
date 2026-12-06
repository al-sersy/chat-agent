
# Contributing to ChatAgent

Thank you for your interest in contributing to ChatAgent!

ChatAgent is an open-source AI agent application focused on
transparent tool execution, real-time streaming, and integration
with the Model Context Protocol (MCP).

## Ways to Contribute

- Report bugs and unexpected behavior.
- Suggest new features and improvements.
- Add integrations with AI model providers.
- Develop additional MCP integrations.
- Improve documentation and examples.
- Improve test coverage, security, and performance.
- Fix frontend or backend issues.

## Getting Started

### Prerequisites

- Python 3.11 or later
- Node.js (a supported LTS version)
- Git
- An OpenRouter API key for live model testing

### Clone the Repository

```bash
git clone https://github.com/al-sersy/chat-agent.git
cd chat-agent
```

### Backend Setup

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment and install dependencies:

```bash
python -m pip install -r requirements.txt
```

Create a local `.env` file using the configuration documented
in the README.

Start the backend:

```bash
python -m uvicorn app.main:app --reload --port 8000
```

### Frontend Setup

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

## Running Tests

Backend:

```bash
cd backend
python -m pytest
```

Frontend:

```bash
cd frontend
npm test
```

## Contribution Workflow

1. Fork the repository.
2. Create a feature or bug-fix branch.
3. Implement your changes.
4. Add or update relevant tests.
5. Update documentation when necessary.
6. Run the relevant test suites.
7. Commit your changes with a descriptive message.
8. Open a pull request against the main branch.

## Architecture Guidelines

- Preserve the separation between domain, application,
  infrastructure, and API layers.
- Keep provider-specific implementations behind interfaces.
- Avoid coupling agent orchestration to specific model providers.
- Maintain compatibility between backend and frontend models.
- Prefer small, focused, testable changes.

## Security Guidelines

- Never commit API keys, credentials, or `.env` files.
- Treat external tool outputs as untrusted input.
- Respect MCP filesystem boundaries.
- Avoid introducing unnecessary dependencies.
- Report sensitive vulnerabilities privately whenever possible.

## Reporting Issues

Please include:

- A clear description of the problem.
- Steps to reproduce the issue.
- Expected and actual behavior.
- Relevant logs with sensitive information removed.
- Python, Node.js, and operating system versions.

## Pull Request Guidelines

Describe the purpose of your changes, implementation details,
testing performed, and any known limitations.

Be respectful, constructive, and open to feedback.

## License

By contributing, you agree that your contributions will be
licensed under the project's MIT License.

Thank you for helping improve ChatAgent!
