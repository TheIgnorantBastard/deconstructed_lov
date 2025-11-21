# Quickstart Guide

This guide provides the basic steps to set up the development environment for the "Legends of Valour AI-Assisted Disassembly" project.

## Prerequisites

- **Python 3.9+**: Ensure Python is installed and in your system's PATH.
- **Ghidra**: Download and install a recent version of Ghidra.
- **Dosbox-X**: Download and install a debug build of Dosbox-X.
- **Git**: Ensure Git is installed and configured.

## Setup Instructions

1.  **Clone the Repository**:
    ```bash
    git clone <repository_url>
    cd <repository_name>
    ```

2.  **Install Python Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: A `requirements.txt` file will be created later in the project.)*

3.  **Configure Ghidra**:
    - Install the `ghidra_bridge` extension. Follow the instructions in the `ghidra_bridge` documentation to set up the server script.
    - Create a new Ghidra project and import the "Legends of Valour" executable.

4.  **Configure Dosbox-X**:
    - Set up a configuration file for "Legends of Valour" that mounts the necessary game files.
    - Ensure the debugger is enabled and you know how to log output to a file.

5.  **Set up Environment Variables**:
    - Create a `.env` file in the root of the project.
    - Add the following variables:
      ```
      GHIDRA_PROJECT_PATH="C:/path/to/your/ghidra/project"
      DOSBOX_CONFIG_PATH="C:/path/to/your/dosbox/conf"
      LOV_EXECUTABLE_PATH="C:/path/to/the/game/executable.exe"
      ```

## Running the System

- **Step 1**: Launch the Ghidra Bridge server.
- **Step 2**: Launch Dosbox-X with the specified configuration.
- **Step 3**: Run the main AI analysis script:
  ```bash
  python scripts/analyze.py
  ```
