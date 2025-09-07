# Step 4: Update the Documentation

This is the core step where you will be making changes to the documentation files.

## Instructions

1.  **Research and Gather Information**: For each item on your to-do list, you will need to find the most accurate and up-to-date information. Good sources include:
    *   The official n8n documentation: [https://docs.n8n.io/](https://docs.n8n.io/)
    *   The n8n community forums: [https://community.n8n.io/](https://community.n8n.io/)
    *   The n8n GitHub repository: [https://github.com/n8n-io/n8n](https://github.com/n8n-io/n8n)

2.  **Update the Index File (`n8n-docs-index.md`)**: For each change, first update the `n8n-docs-index.md` file. This may involve adding new lines for new sections or modifying existing lines. Ensure that any additions or modifications maintain the existing structure and formatting (e.g., proper markdown linking, consistent headings). Refer to `steps/02_compare_with_local_documentation.md` for guidance on ordering new sections.

3.  **Update the Main Documentation File (`n8n-docs-llms.txt`)**: Next, update the `n8n-docs-llms.txt` file with the new or updated content. It's crucial that the content in this file is consistent with the index. When making manual updates, be extremely careful to preserve the LLM-optimized format: avoid adding HTML artifacts, ensure clean line breaks, and maintain consistent markdown where applicable. This file is intended for machine readability, so prioritize structure and cleanliness.

## Example

*   **For the Gemini Node**: You would add a new section to `n8n-docs-index.md` for the Gemini Node, and then add the full documentation for the Gemini Node to `n8n-docs-llms.txt`.
*   **For the Code Node update**: You would find the existing "Code Node" section in `n8n-docs-llms.txt` and add the new information about Python in Code actions.
