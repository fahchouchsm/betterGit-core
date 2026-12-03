# BetterGit Core

[![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Maven](https://img.shields.io/badge/Build-Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![JGit](https://img.shields.io/badge/Engine-Eclipse%20JGit%207.3-F05032?style=flat-square&logo=git&logoColor=white)](https://www.eclipse.org/jgit/)
[![JUnit 5](https://img.shields.io/badge/Tests-JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white)](https://junit.org/junit5/)

**BetterGit Core** is a modular Java 21 Git engine and interactive CLI that wraps Eclipse JGit with structured repository inspection, fine-grained staging workflows, an embeddable service API (powering [betterGit-desktop](https://github.com/fahchouchsm/betterGit-desktop)), and multi-provider AI commit documentation.

---

## Key Features

- **Structured JGit Engine (`JGitManager`):** Typed repository state, diff/change details (`GitChanges`, `GitChangeDetails`), commit execution, and domain-specific exception handling.
- **Embeddable Service API (`BetterGitService`):** Clean JSON/API boundary designed to be consumed both from the interactive terminal (`Picocli` + `JLine`) and from the native Tauri desktop client.
- **Multi-Provider AI Commit Documentation (`CommitDocumentar`):** Pluggable protocol layer supporting **Anthropic**, **Google Gemini**, and **OpenAI-compatible** endpoints to draft and finalize structured commit documentation from staged diffs.
- **Automated Testing:** Unit test suite built with JUnit 5 (`junit-jupiter`).

## Architecture Overview

```text
src/main/java/io/fahchouchsm/betterGitCore/
├── JGitManager/          # Core JGit operations, diff models & typed Git exceptions
├── ai/                   # AiSystem, CommitDocumentar & Anthropic / Gemini / OpenAI protocols
├── api/                  # BetterGitService, ApiConsole & view/request DTOs
└── ...                   # Interactive Picocli + JLine CLI commands
```

## Tech Stack

- **Language & Build:** Java 21, Apache Maven
- **Git Engine:** Eclipse JGit `7.3`
- **CLI & Terminal UX:** Picocli `4.7`, JLine `4.1`
- **Serialization & Testing:** Gson `2.14`, JUnit Jupiter `5.11`

## Getting Started

### Prerequisites
- JDK 21+
- Maven 3.9+

### Build & Run Tests

```bash
# Run test suite
mvn test

# Build executable JAR
mvn clean package
```

### Configuration

Copy `.env.example` and configure your preferred AI provider key (optional — Git operations work fully offline):

```bash
cp .env.example .env
```

## Companion App

Looking for the visual commit graph and drag-and-drop staging UI? See [**betterGit-desktop**](https://github.com/fahchouchsm/betterGit-desktop).
