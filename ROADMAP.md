
# ChatAgent Roadmap

## Vision

ChatAgent aims to provide an accessible, transparent, and
extensible foundation for building AI agents using open
standards such as the Model Context Protocol (MCP).

The project prioritizes modular architecture, observable
tool execution, developer experience, reliability, and security.

## Current Capabilities

- [x] FastAPI backend
- [x] Vue 3 and TypeScript frontend
- [x] Real-time Server-Sent Events streaming
- [x] MCP filesystem integration
- [x] OpenRouter model integration
- [x] Provider-independent model and tool interfaces
- [x] Transparent tool execution
- [x] Local conversation persistence
- [x] Backend unit and integration tests
- [x] Frontend unit and component tests

## Phase 1 - Reliability and Developer Experience

- [ ] Configure continuous integration.
- [ ] Expand streaming endpoint integration tests.
- [ ] Improve local development setup.
- [ ] Add Docker-based development environments.
- [ ] Introduce structured logging.
- [ ] Add an offline mock model provider.
- [ ] Improve error handling and recovery.

## Phase 2 - Model Provider Integrations

- [ ] Add native Anthropic Claude API integration.
- [ ] Add configurable model provider selection.
- [ ] Support local models through Ollama.
- [ ] Implement provider fallback strategies.
- [ ] Improve context and token management.
- [ ] Introduce configurable model parameters.

## Phase 3 - MCP Ecosystem Expansion

- [ ] Support multiple MCP servers.
- [ ] Add configurable MCP server connections.
- [ ] Introduce tool permission controls.
- [ ] Support remote MCP connections.
- [ ] Improve tool discovery and validation.
- [ ] Add reusable MCP integration examples.

## Phase 4 - Security and Production Readiness

- [ ] Introduce session-scoped agent orchestration.
- [ ] Implement authentication and authorization.
- [ ] Add server-side conversation persistence.
- [ ] Introduce configurable rate limiting.
- [ ] Strengthen filesystem sandbox validation.
- [ ] Add prompt injection resistance tests.
- [ ] Introduce user confirmation for sensitive tool actions.
- [ ] Add dependency and security scanning.

## Phase 5 - Community and Ecosystem

- [ ] Publish developer tutorials.
- [ ] Provide reusable agent implementation examples.
- [ ] Publish versioned releases and changelogs.
- [ ] Improve accessibility and user experience.
- [ ] Document extension points for contributors.
- [ ] Collect community feedback and prioritize improvements.

## Six-Month Development Objectives

The proposed priorities for the next six months are:

1. Establish reliable automated testing and CI.
2. Expand model provider support, including Anthropic Claude.
3. Improve MCP integrations and tool permissions.
4. Strengthen security and session isolation.
5. Publish documentation, examples, and versioned releases.
6. Encourage genuine external contributions.

## Contributing

Community feedback and contributions are welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

This roadmap represents planned work, not guaranteed delivery
dates. Priorities may change based on community needs, technical
constraints, and available development time.
