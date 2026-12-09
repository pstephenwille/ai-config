# AI Adoption Strategy in Software Engineering

## 1. Semantic & Domain Alignment

* **Enterprise Ontology**
    * Provides a global map of core business entities and relationships, stopping AI agents from inventing
      conflicting data models across departments.
* **Domain Ontology**
    * Scopes entity rules and relationships to a specific business area, keeping the context window small and
      accurate for specialized agents.
* **Ubiquitous Language**
    * Aligns human prompts, product specs, and codebase symbols around identical terms, eliminating translation
      errors for the LLM.

## 2. Structural Contracts & Reuse

* **Published Contracts (e.g., OpenAPI, GraphQL, AsyncAPI, Protobuf)**
    * Gives AI agents hard, machine-readable boundaries for inputs and outputs, preventing breaking changes across
      service lines.
* **Enterprise Design System**
    * Constrains UI generation to approved components, style tokens, and accessibility standards, drastically
      reducing frontend hallucinations.
* **Shared Components**
    * Limits agents to using proven, battle-tested building blocks, instead of duplicating them across projects.

## 3. Codebase Hygiene

* **Self-Documenting Code**
    * Express intent through clear, meaningful names and abstractions so that the purpose and behavior of the code are 
      immediately understandable to both developers and AI agents.
* **Clean Code**
    * Small, single-responsibility functions fit cleanly into context windows and allow agents to make isolated
      edits safely.

## 4. Steering, Discovery & Automated Verification

* **Centralized Agent Rules & Skills (e.g., `CLAUDE.md`, Shared Skills & Plugins)**
    * Rules and skills repo keeps every developer and agent building
      software the same way. Rules hold always-on conventions loaded into every session; skills hold task-specific
      workflows loaded only when needed.
* **Context Delivery (Skills, MCP Servers, Machine-Readable Indexes)**
    * Lets agents look up context on demand, such as ontologies, API ownership, and design system components, all
      without bloating the base context window.
* **Tests (Unit, Integration, Contract, E2E)**
    * Acts as the ultimate deterministic feedback loop, allowing agents to self-correct until behavior is proven
      valid.
* **Static Code Analysis (Linters, Type Checkers, SAST)**
    * Provides instant, sub-second syntax, type, and security feedback before more expensive test suites run.
