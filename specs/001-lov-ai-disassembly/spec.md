# Feature Specification: Legends of Valour AI-Assisted Disassembly

**Feature Branch**: `001-lov-ai-disassembly`  
**Created**: 2025-11-21  
**Status**: Draft  
**Input**: User description: "Legends of Valour AI-Assisted Disassembly This project specifies an AI-assisted reverse engineering system for the original Legends of Valour (LOV) DOS executable, utilizing Gemini 3 Pro as an active agent and Gemini Code Wiki/CLI to create a living, auto-documented knowledge base1. The system integrates Dosbox-X dynamic analysis with a Ghidra/IDA Pro disassembler via the MCP protocol to systematically map all game functions, extract assets (dialogs, items, maps), and generate structured data suitable for a UE5.7 reconstruction2. Key Innovations and Goals The core innovation is transforming static reverse engineering into a dynamic, AI-curated process33. Active AI Agent: Gemini 3 Pro acts as a Gameplay Agent that controls the game via scripted inputs, correlating observed game behavior with disassembled code and automatically suggesting function names and comments444. Living Documentation: Gemini Code Wiki monitors the version control repository and automatically regenerates comprehensive documentation (including architecture diagrams, cross-references, and function descriptions) after every annotation commit, ensuring the documentation is never stale55555555. Local Secure Interface: Gemini CLI provides the team with a secure, local conversational interface to query the Code Wiki, trace execution paths, and find code context without manual searching6666. Asset Extraction: The system automates the extraction of all game assets, including dialog trees (JSON), item databases (YAML), and map geometry, for direct import into Unreal Engine 5.77777. System Components The workflow is driven by five integrated subsystems8: Emulation Layer: Dosbox-X (debug build) for game execution, memory tracing, and scripted input. Disassembly Layer: IDA Pro or Ghidra for static analysis, with a custom MCP Server for AI bridge. AI Analysis Layer: Gemini 3 Pro for gameplay automation, code analysis, and annotation generation. Documentation Layer: Gemini Code Wiki and Gemini CLI for auto-generated knowledge management and access. Data Extraction Layer: Python scripts to structure and export assets to JSON/YAML for UE5.79. Workflow Summary (Dynamic Exploration) The process is iterative, focusing on systems like Inventory, Dialog, and Map101010101010101010: Action Trigger: Gemini 3 agent performs an action (e.g., equip item) in Dosbox-X, triggering breakpoints. Data Capture: Memory diffs, call stacks, and screen captures are logged. Code Correlation: Gemini 3 analyzes the data to correlate memory changes with specific disassembled functions. Annotation & Commit: The agent suggests function labels (e.g., inventory_add_item), which are committed to Git. Code Wiki Update: The commit automatically triggers the Gemini Code Wiki to update all related documentation, diagrams, and cross-references11. This project aims for complete documentation, 100% asset extraction, and validated code-to-behavior correlation to ensure a faithful reconstruction12."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Correlate Gameplay with Disassembly (Priority: P1)

As a reverse engineer, I want the AI agent to perform actions in the game (e.g., equip an item, talk to an NPC) to automatically trigger breakpoints, analyze the resulting memory and stack changes, and suggest relevant function names (e.g., `inventory_add_item`) in the disassembler.

**Why this priority**: This is the core innovation of the project, transforming a manual and tedious process into a dynamic, AI-assisted workflow. It directly accelerates the primary goal of mapping the game's executable.

**Independent Test**: This can be tested by scripting a single, simple action (like opening the inventory). The test passes if the system correctly triggers a breakpoint, captures data, and the AI suggests a plausible function name that is then committed. This delivers the immediate value of AI-driven code annotation.

**Acceptance Scenarios**:

1. **Given** the game is running in the emulation layer and attached to the disassembler, **When** the AI agent triggers a scripted "equip item" action, **Then** the system hits a relevant breakpoint and captures the memory diff and call stack.
2. **Given** memory and call stack data has been captured, **When** the AI analyzes the data, **Then** it suggests a descriptive function label and comment, which is committed to version control.

---

### User Story 2 - Access Living Documentation (Priority: P2)

As a developer, I want to use a local, conversational CLI to ask questions about the game's code (e.g., "Where is the function for adding items to the inventory?") and get an immediate, accurate answer based on the most recent reverse-engineering findings.

**Why this priority**: This makes the knowledge gained from reverse engineering immediately accessible and searchable for the entire team, preventing information silos and ensuring the documentation is used effectively for the UE5.7 reconstruction.

**Independent Test**: This can be tested after a single function has been annotated (from User Story 1). A developer can query the CLI for that function. The test passes if the CLI returns the correct function description and location, demonstrating the value of an auto-documented knowledge base.

**Acceptance Scenarios**:

1. **Given** an annotation for `inventory_add_item` has been committed to Git, **When** a developer queries the Gemini CLI with "find inventory add function", **Then** the CLI returns the correct function name, its documentation, and a link to the source.
2. **Given** a commit has been made, **When** the Gemini Code Wiki process runs, **Then** the comprehensive documentation is regenerated and updated within 5 minutes.

---

### User Story 3 - Extract Game Assets (Priority: P3)

As a game designer, I want the system to automatically extract all game assets, such as dialog trees, item databases, and map geometry, into structured, human-readable data files (JSON/YAML) suitable for import into Unreal Engine.

**Why this priority**: This directly supports the goal of a faithful UE5.7 reconstruction by providing the necessary content in a ready-to-use format, saving hundreds of hours of manual data entry and reducing errors.

**Independent Test**: The asset extraction for a single category (e.g., items) can be tested independently. The test passes if the system generates a YAML file containing all the game's item data, which can then be validated against the in-game item list.

**Acceptance Scenarios**:

1. **Given** the system has identified the data structures for game items, **When** the data extraction script is run, **Then** a complete `items.yaml` file is generated.
2. **Given** the system has identified the data structures for dialog, **When** the data extraction script is run, **Then** a set of JSON files representing all dialog trees is generated.

---

### Edge Cases

- How does the system handle game crashes or hangs during AI-driven exploration?
- What happens if the AI agent gets stuck in an unrecoverable game state?
- How does the system handle ambiguous data that could be interpreted as multiple different assets?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST integrate a DOS emulator (Dosbox-X) with a static analysis disassembler (Ghidra or IDA Pro).
- **FR-002**: An AI agent MUST be able to send scripted inputs to control the game running in the emulator.
- **FR-003**: The system MUST capture memory diffs, call stacks, and screen captures when breakpoints are triggered.
- **FR-004**: The AI agent MUST analyze captured data to generate and suggest function names and comments.
- **FR-005**: A commit of new annotations to the version control system MUST automatically trigger the regeneration of all related documentation.
- **FR-006**: The system MUST provide a secure, local conversational interface (CLI) for querying the knowledge base.
- **FR-007**: The system MUST extract all game dialog trees into a structured JSON format.
- **FR-008**: The system MUST extract the complete game item database into a structured YAML format.
- **FR-009**: The system MUST extract all map geometry into a structured format suitable for import into a modern game engine.

### Key Entities *(include if feature involves data)*

- **Game Function**: Represents a function within the disassembled executable. Key attributes include its memory address, a human-readable label (e.g., `inventory_add_item`), AI-generated comments, and cross-references to other functions.
- **Game Asset**: Represents a piece of game content extracted from the executable. This includes Dialog Trees (JSON), Item Databases (YAML), and Map Geometry (structured data).
- **Annotation**: Represents the output from the AI Analysis Layer, typically a suggested function label or comment tied to a specific memory address, which is then committed to version control.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of game functions are mapped with descriptive labels and comments.
- **SC-002**: 100% of game assets (dialogs, items, maps) are extracted into the specified structured formats with no data loss.
- **SC-003**: Code-to-behavior correlation is validated for all major game systems, ensuring a faithful reconstruction.
- **SC-004**: The documentation wiki is automatically updated within 5 minutes of a new annotation being committed to the repository.
- **SC-005**: A developer can find the relevant code for any major game action (e.g., "equip item", "cast spell") via the conversational CLI in under 60 seconds.