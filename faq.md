# Frequently Asked Questions

This FAQ answers common questions about using the GitHub documentation
guides in this repository.

## Why can't I edit or create a file?

Confirm that you are signed in to GitHub.com in a desktop browser and that
you have write access to the repository. The guides also assume that you
already have an existing repository and have opened its **Code** tab.

If you can only view the files, ask the repository owner for write access
before continuing.

## Why is **Commit changes…** disabled?

Check that the file name and the editor are not empty. Enter a short commit
message, choose the branch where the change should be saved, and then
select **Commit changes**. After the page reloads, reopen the file to
confirm that the change was saved.

## Why does my screenshot not appear?

Check that the image is stored at `assets/task-1.png` and that the Markdown
uses the same folder, file name, and extension:

`![The Add file menu showing the Upload files option](assets/task-1.png)`

Select **Preview** and confirm that the image appears. If it does not,
confirm that `assets` is plural and that `task-1.png` uses lowercase
letters. The path is case-sensitive.

## Where should I place a screenshot?

Place a screenshot next to the instruction or result it helps explain.
Use an image only when it answers a reader's question:

- Put the Add file menu screenshot after the relevant upload or README step.
- Put the rendered notes screenshot in the quick-start result check.
- Keep the surrounding text useful if the image cannot be displayed.

## What should I check before committing a change?

Select **Preview** before you commit. Confirm that:

- headings and numbered steps render correctly;
- quoted interface labels match the live GitHub page;
- guide links and relative image paths open the intended file;
- the commit message explains what changed and why.

## How do I report an unclear instruction?

1. Open the repository's **Issues** tab and search for an existing report.
2. If no matching issue exists, select **New issue**.
3. Use a title that names the file and the unclear step.
4. Describe the location, what is unclear, the expected information, and a
   proposed fix.
5. Select **Create** and keep the issue link for follow-up.
