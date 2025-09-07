# Step 1: Check for New Releases

This is the first step in the documentation update process. The goal is to identify any changes in the n8n project that may require documentation updates.

## Instructions

1.  **Retrieve Last Update Date**: First, read the `LAST_UPDATE_CHECK.md` file in the repository root to get the date of the last documentation update check. This date will serve as your starting point for reviewing new releases.

2.  **Navigate to the n8n GitHub Releases Page**: Open your web browser and go to the following URL:
    [https://github.com/n8n-io/n8n/releases](https://github.com/n8n-io/n8n/releases)

3.  **Review Recent Releases and Change Logs**: Look at releases published *after* the date retrieved from `LAST_UPDATE_CHECK.md`. Read through the release notes and any associated changelog entries. Identify new features, updates to existing features, bug fixes, or any other changes that might be relevant to the n8n documentation (e.g., new nodes, updated node functionality, changes in core concepts that users interact with). Consider changes that directly impact user interaction or the functionality of n8n workflows.

## Example

Let's say you are checking the releases and you see the following entry:

> **n8n@1.110.1**
>
> -   **Bug Fix**: Gemini Node: Allow Nano Banana model to be selected.
> -   **Feature**: Added Python support to Code actions.

From this, you can identify two potential documentation changes:

*   The "Gemini Node" has been updated.
*   There is a new feature related to Python in "Code actions".

These are the kinds of changes you should be looking for.
