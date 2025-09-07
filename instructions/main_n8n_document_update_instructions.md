# Main n8n Document Update Instructions

This document outlines the high-level process for updating the local n8n documentation based on the latest official releases.

## Prerequisites

Before starting the update process, ensure you have the following tools and knowledge:

*   **Web Browser**: For navigating to n8n GitHub releases and official documentation.
*   **Text Editor**: For opening and editing `.md` and `.txt` files.
*   **Git**: Basic familiarity with Git for reviewing changes and committing updates.
*   **Archon MCP Server**: This project prioritizes Archon for task management. Ensure you are familiar with its usage as outlined in `GEMINI.md`.
*   **Optional: Automated Scripting**: If available, knowledge of running scripts for documentation regeneration (as detailed in Step 5).

## CRITICAL: Archon Workflow Integration

As detailed in `GEMINI.md`, this project utilizes the Archon MCP server for task management. **ALWAYS prioritize Archon for managing your tasks during this update process.** Only use local to-do lists (as described in Step 3) if Archon is explicitly unavailable or for personal, secondary tracking.

## Process Overview

This process is broken down into the following steps. Each step has its own detailed instruction file.

1.  [Check for New Releases](./steps/01_check_for_new_releases.md)
2.  [Compare with Local Documentation](./steps/02_compare_with_local_documentation.md)
3.  [Create a To-Do List](./steps/03_create_a_todo_list.md)
4.  [Update the Documentation](./steps/04_update_the_documentation.md)
5.  [Regenerate n8n-docs-llms.txt](./steps/05_regenerate_llms_txt.md)
6.  [Cleanup](./steps/06_cleanup.md)
