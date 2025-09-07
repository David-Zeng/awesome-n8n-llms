# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## **CRITICAL: Archon MCP Server Integration**

This project uses the Archon MCP server for knowledge management, task tracking, and project organization. **ALWAYS prioritize Archon MCP server task management.**

**Mandatory Archon Workflow Principles:**
Always complete the full Archon specific task cycle before any coding:
1.  **Check Current Task**
2.  **Research for Task**
3.  **Implement the Task**
4.  **Update Task Status**
5.  **Get Next Task**
6.  **Repeat Cycle**

**NEVER skip task updates with the Archon MCP server. NEVER code without checking current tasks first.**

If the Archon MCP server is unavailable, the `TodoWrite` tool should be used as a secondary task tracking system.

## **Codebase Overview**

This repository serves as a community-driven knowledge base for n8n workflows and resources, focusing on providing LLM-optimized documentation.

**Key Files and Directories:**

*   `n8n-docs-index.md`: An index file that outlines the structure of the n8n documentation.
*   `n8n-docs-llms.txt`: The primary output file containing the complete, LLM-optimized n8n documentation, last updated on June 24th, 2025.
*   `instructions/`: This directory contains detailed, multi-step instructions for maintaining and updating the `n8n-docs-index.md` and `n8n-docs-llms.txt` files based on new n8n releases.

## **Common Development Tasks**

### **Documentation Update Process**

The core development task in this repository involves updating the n8n documentation. The process is defined in `instructions/main_n8n_document_update_instructions.md` and its sub-steps:

1.  **Check for New Releases**: Identify new features, updates, or bug fixes from the official n8n GitHub releases. (`instructions/steps/01_check_for_new_releases.md`)
2.  **Compare with Local Documentation**: Determine if `n8n-docs-index.md` needs updates or new sections based on release notes. (`instructions/steps/02_compare_with_local_documentation.md`)
3.  **Create a To-Do List**: Generate a structured to-do list (using `instructions/todo_list_template.md`) for identified documentation changes. (`instructions/steps/03_create_a_todo_list.md`)
4.  **Update the Documentation**: Research and update `n8n-docs-index.md` and `n8n-docs-llms.txt` with accurate and up-to-date information from official n8n sources. (`instructions/steps/04_update_the_documentation.md`)
5.  **Regenerate n8n-docs-llms.txt**: (Details not yet read, but part of the process). (`instructions/steps/05_regenerate_llms_txt.md`)
6.  **Cleanup**: (Details not yet read, but part of the process). (`instructions/steps/06_cleanup.md`)

### **Build, Lint, and Test Commands**

Explicit commands for building, linting, or running tests are not defined in the provided `README.md` or instruction files. These would need to be determined based on the project's specific setup if applicable.

## **Contribution Guidelines**

The project is community-driven, encouraging contributions such as:

*   Submitting n8n workflow templates.
*   Improving the `n8n-docs-llms.txt` file.
*   Reporting issues.
*   Suggesting new features.
*   Improving general documentation (guides, tutorials).
