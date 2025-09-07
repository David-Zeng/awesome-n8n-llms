# Step 6: Cleanup

This is the final step in the documentation update process. The goal is to ensure that the repository is clean and ready for the next update.

## Instructions

1.  **Remove Temporary Files**: If you created any temporary files or directories during the update process (e.g., for staging new content), delete them now.

2.  **Update Last Check Date**: Before committing, update the `LAST_UPDATE_CHECK.md` file in the repository root with the current date (YYYY-MM-DD). This will serve as the anchor for the next update cycle.

3.  **Review Your Changes and Run Lint/Format**: Before committing your changes, it's a good practice to review all the files you have modified to ensure that there are no errors or inconsistencies. If your project has `lint` or `format` commands (e.g., `npm run lint`, `prettier --write .`), run them now to ensure code style consistency.

4.  **Commit Your Changes**: Once you are satisfied with your changes, and have confirmed they are linted/formatted correctly, commit them to the repository with a clear and descriptive commit message. It is highly recommended to review the `git diff` output before finalizing the commit to ensure only intended changes are included.

## Example

If you created a temporary directory named `tmp`, you would run the following command to remove it:

```bash
rm -rf tmp
```
