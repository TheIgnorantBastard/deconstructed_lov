# Research & Decisions

This document records the decisions made to resolve the "NEEDS CLARIFICATION" items from the implementation plan.

## 1. Dosbox-X Scripting Method

- **Decision**: We will use the `pywinauto` library in Python to script Dosbox-X.
- **Rationale**: `pywinauto` allows for robust automation of Windows GUI applications. It can send keystrokes, click on UI elements, and read text from the application window. This provides a flexible way to control the game and interact with the Dosbox-X debugger without needing to create a custom Dosbox-X build or deal with complex IPC at the emulator level. It's also a well-documented and mature library.
- **Alternatives considered**:
  - **Custom Dosbox-X build**: This would provide the most control but also requires deep knowledge of the Dosbox-X source code and significant effort to maintain.
  - **Direct memory manipulation**: Tools like Cheat Engine could be used, but this is less reliable and harder to script.

## 2. Gemini Code Wiki & CLI Architecture

- **Decision**:
  - **Code Wiki**: We will use `MkDocs`, a static site generator, along with a custom Python script. The script will be triggered by a Git hook, parse the disassembly listings and annotations, and generate Markdown files for MkDocs to build.
  - **CLI**: The Gemini CLI will be a `Python` application using the `click` library for command-line parsing. It will directly query the generated Markdown files or a simple index created during the build process.
- **Rationale**:
  - **MkDocs** is simple, highly extensible, and produces clean, searchable documentation sites. A custom script provides the flexibility to parse any annotation format we define.
  - **Python and `click`** for the CLI are a standard and powerful combination for creating user-friendly command-line tools. This approach keeps the documentation and query layers decoupled but consistent.
- **Alternatives considered**:
  - **Heavier wiki software (e.g., DokuWiki, Confluence)**: These are overly complex for this project's needs and would require more setup and maintenance.
  - **Custom web application**: Building a full web app for the wiki is unnecessary and would be a significant time sink.

## 3. IPC Mechanism for Emulator-AI Communication

- **Decision**: Communication will be file-based. Dosbox-X's debugger output (memory dumps, register states) will be logged to a temporary file. The AI agent will monitor this file for changes.
- **Rationale**: A file-based approach is the simplest and most decoupled method for this use case. Dosbox-X's logging capabilities are sufficient for our needs. This avoids the complexity of setting up and managing real-time IPC like sockets or named pipes, which is not strictly necessary for the turn-based nature of the analysis (action -> breakpoint -> analysis).
- **Alternatives considered**:
  - **Sockets/Named Pipes**: These offer real-time communication but are more complex to implement and debug, especially when bridging between different process architectures.
  - **Direct process memory reading**: This is highly platform-dependent and brittle.

## 4. Game Asset Data Schemas

- **Decision**: We will use established community standards where possible and create clear, self-documenting schemas.
  - **Items/Spells**: A simple YAML structure with key-value pairs for stats. Example: `- id: SWORD_01, name: "Iron Sword", damage: 5, value: 10`.
  - **Dialogs**: A tree-like JSON structure, similar to formats used by tools like Twine. Each node will have a unique ID, speaker, text, and an array of responses that link to other node IDs.
  - **Maps**: We will use the `Tiled` map editor's JSON format as the target for our extracted map data.
- **Rationale**: Adopting existing standards (like the Tiled format) saves significant time and allows us to use existing tools for viewing and editing the data. For other assets, a clean, human-readable format is prioritized for ease of use in the UE5.7 reconstruction.
- **Alternatives considered**:
  - **Custom binary formats**: These are more compact but are opaque and require custom tools to view or edit.
  - **A single large database file**: This is less flexible and harder to manage under version control than separate, human-readable files.
