# User Guide

This guide covers the two tasks that follow the quick start: uploading a
screenshot to `assets/` and linking it in the guides. It uses the same
product, platform, and reader as the quick start.

## Upload a screenshot to the repository

### Before you start

- You are signed in to GitHub.com in a desktop browser.
- You have an existing repository with edit access.
- You have a PNG screenshot saved on your computer, named `task-1.png`.

### Steps

1. On the Code page, open the `assets/` folder.
2. Select **Add file**, then **Upload files**.
3. Drag the screenshot into the upload area, or choose it from your
   computer. Rename it to `task-1.png` if needed.
4. Select **Commit changes…**, enter a message such as `Add task-1
   screenshot`, and commit directly to the `main` branch.

![The Add file menu showing the Upload files option](assets/task-1.png)

### Check the result

Open the `assets/` folder in the repository. Confirm that `task-1.png`
appears there and opens as a PNG image.

## Link the screenshot in the README

### Before you start

- The screenshot is already stored in `assets/`.
- You know where in the README the image belongs: after the project
  introduction.

### Steps

1. Open `README.md` and select the pencil icon.
2. Place the following line after the introductory paragraph. Replace the
   description with your own alt text if the control changes.

   `![The Add file menu showing the Upload files option](assets/task-1.png)`

3. Select **Preview** and check that the image renders.
4. Select **Commit changes…** and commit directly to the `main` branch.

### Check the result

Return to the repository's main page, open `README.md`, and confirm
that the screenshot appears immediately below the project introduction.
The alt text should describe the Add file menu and the Upload files option.

## If it does not work

- If the image does not render, check that the folder name, file name,
  and extension in the link match the stored file exactly:
  `assets/task-1.png`.
- If you cannot upload the file, confirm that you are signed in and have
  edit access to the repository.

## Related

- [Quick start: Add a Markdown file](quick-start.md)
- [Project overview](README.md)
