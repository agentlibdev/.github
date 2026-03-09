<div align="center">
# AgentLib

### The open library of AI agents

Discover, publish and reuse portable AI agents.

🌐 https://agentlib.dev
</div>

------------------------------------------------------------------------

## About AgentLib

**AgentLib** is an open platform designed to make AI agents
**discoverable, reusable and portable**.

The goal is to provide a shared ecosystem where developers can:

-   publish agent definitions
-   discover agents created by the community
-   reuse existing agents in their own systems
-   collaborate and improve agents over time

AgentLib focuses on **simplicity, portability and open collaboration**.

------------------------------------------------------------------------

## What is an agent?

In AgentLib, an **agent** is a reusable definition of behavior.

An agent may include:

-   instructions or prompts
-   tool integrations
-   input and output definitions
-   documentation
-   metadata and versioning

Agents are designed to be portable and easy to understand.

Typical files in an agent repository include:

    agent.yaml
    agent.md
    README.md

------------------------------------------------------------------------

## Example agent definition

``` yaml
apiVersion: agentlib.dev/v1
kind: Agent

metadata:
  namespace: raul
  name: code-reviewer
  version: 0.1.0
  title: Code Reviewer
  description: Reviews pull requests and suggests improvements
  license: MIT

spec:
  tools:
    - github.get_pull_request
    - github.comment_pull_request

  inputs:
    - repository
    - diff
    - context

  outputs:
    - summary
    - inline_comments
```

------------------------------------------------------------------------

## Core principles

AgentLib is built around a few simple principles.

### Portability

Agents should be easy to move between systems.

### Transparency

Agent behavior should be clearly documented and readable.

### Versioning

Agents evolve over time and every version should remain reproducible.

### Collaboration

Agents should be easy to share, fork and improve.

------------------------------------------------------------------------

## Platform components

AgentLib consists of several core components.

### Agent Registry

A public catalog of agents that can be searched and discovered.

### Agent Specification

A standard format describing how agents are defined and structured.

### Developer Tools

Tools that allow developers to validate, publish and install agents.

### Documentation

Guides and references to help developers create high-quality agents.

------------------------------------------------------------------------

## Organization repositories

The AgentLib organization contains multiple repositories that support
the ecosystem.

Examples include:

    agentlib        → core platform
    agent-schema    → agent specification
    agent-cli       → command line tools
    agent-examples  → example agents
    agent-templates → starter templates
    docs            → documentation

------------------------------------------------------------------------

## Contributing

AgentLib is an open project and contributions are welcome.

You can contribute by:

-   publishing agents
-   improving the specification
-   submitting code improvements
-   writing documentation
-   reporting issues

More details will be available in each repository.

------------------------------------------------------------------------

## Roadmap

Initial milestones include:

-   defining the agent specification
-   building the public agent registry
-   enabling agent publishing
-   providing developer tooling
-   creating example agents and templates

------------------------------------------------------------------------

## Links

Website\
https://agentlib.dev

GitHub organization\
https://github.com/agentlibdev

------------------------------------------------------------------------

<div align="center">
Building an open ecosystem for reusable AI agents.
</div>
