# Publish PDF Split & Rename on GitHub Pages

This guide assumes your GitHub username is **bryanssss** and the new repository will be called **pdf-split-and-rename**.

Your final free website will be:

```text
https://bryanssss.github.io/pdf-split-and-rename/
```

Nobody needs to install the software. They simply open that link in a browser.

## Part 1 — Create the New Repository

1. Open GitHub in your browser and sign in.
2. Click the **+** button in the top-right corner.
3. Click **New repository**.
4. In **Repository name**, enter:

```text
pdf-split-and-rename
```

5. In **Description**, paste:

```text
Free private browser tool to split PDF files by text, keyword or page count and automatically rename every output PDF.
```

6. Choose **Public**.
7. Do not add a README, licence or `.gitignore`; they are already inside the prepared project.
8. Click **Create repository**.

## Part 2 — Clone It with GitHub Desktop

1. Open **GitHub Desktop**.
2. Click **File → Clone repository**.
3. Choose the **GitHub.com** tab.
4. Select `bryanssss/pdf-split-and-rename`.
5. Choose an easy local path, such as your existing `GITHUB` folder.
6. Click **Clone**.

## Part 3 — Open the Correct Folder

1. In GitHub Desktop, make sure the top-left repository says `pdf-split-and-rename`.
2. Click **Show in Explorer**.
3. Windows opens the folder connected to the new repository.
4. Keep that folder open.

## Part 4 — Copy the Prepared Software

1. Download `pdf-split-and-rename-github-ready.zip`.
2. Right-click the ZIP and choose **Extract All**.
3. Open the extracted folder.
4. Press **Ctrl + A** to select everything inside it.
5. Press **Ctrl + C** to copy.
6. Return to the empty `pdf-split-and-rename` folder opened by GitHub Desktop.
7. Press **Ctrl + V**.

The files must be directly inside the repository folder. You should see:

```text
.github
assets
app.js
index.html
README.md
styles.css
```

Do not put the whole extracted folder inside the repository as another nested folder.

## Part 5 — Commit the Files

1. Return to GitHub Desktop.
2. Wait several seconds.
3. The left side should show many changed files.
4. In the **Summary** box, type:

```text
Add PDF Split and Rename application
```

5. Click **Commit to main**.
6. When the commit finishes, click **Push origin** at the top.
7. Wait until the upload finishes.

## Part 6 — Enable the Free Website

1. In GitHub Desktop, click **View on GitHub**.
2. On the repository page, click **Settings**.
3. In the left menu, click **Pages**.
4. Under **Build and deployment**, find **Source**.
5. Select **GitHub Actions**.

The project already contains the deployment workflow, so there is no code to type.

## Part 7 — Watch the Deployment

1. Click the **Actions** tab near the top of the repository.
2. Open **Deploy PDF Split & Rename to GitHub Pages**.
3. Wait for the yellow circle to become a green tick.
4. This normally takes one or two minutes.

When the workflow has a green tick, open:

```text
https://bryanssss.github.io/pdf-split-and-rename/
```

## Part 8 — Add the Live Link to the Repository

1. Return to the main repository page.
2. Find the **About** box on the right.
3. Click its small gear icon.
4. In **Description**, paste:

```text
Free private browser tool to split PDFs by text, keyword or page count and automatically rename the results. No installation required.
```

5. In **Website**, paste:

```text
https://bryanssss.github.io/pdf-split-and-rename/
```

6. Click **Save changes**.

## Part 9 — Test the Live Tool

Use a small test PDF first.

1. Open the live website.
2. Upload a PDF with several pages.
3. Try **One file per page**.
4. Click **Analyse PDF and create split plan**.
5. Check the filenames.
6. Download the ZIP.
7. Open the ZIP and verify the PDFs.
8. Click the PayPal support button and confirm your donation page opens.

Then test text-area selection, keyword splitting and OCR with suitable sample files.

## Updating the Software Later

1. Replace or edit files inside your local `pdf-split-and-rename` repository folder.
2. Open GitHub Desktop.
3. Enter a short Summary describing the change.
4. Click **Commit to main**.
5. Click **Push origin**.
6. GitHub automatically rebuilds the live page.

## If the Commit Button Is Grey

A grey **Commit to main** button means GitHub Desktop sees zero changed files.

Check that `index.html`, `app.js` and `styles.css` are directly inside the folder opened by **Show in Explorer**. If they are present and GitHub still shows zero changes, open the repository online; the files may already have been committed and uploaded.
