# Task 5 - Deploy a Static Website Using GitHub Pages

## Objective
Host a static website for free using GitHub Pages.

## Project files
- `index.html` - Website content and structure.
- `style.css` - Website design and responsive layout.
- `README.md` - Project and deployment instructions.

## Deploy using GitHub website (no Git CLI required)

1. Sign in to your GitHub account.
2. Create a **public** repository.
3. For the exact user-site URL shown in the task, name the repository:
   `YOUR-GITHUB-USERNAME.github.io`
   Replace `YOUR-GITHUB-USERNAME` with your actual GitHub username.
4. Open the new repository and choose **Add file -> Upload files**.
5. Upload `index.html`, `style.css`, and `README.md` from this folder.
6. Click **Commit changes**.
7. Open the repository **Settings**.
8. Select **Pages** from the left menu.
9. Under **Build and deployment**, choose **Deploy from a branch**.
10. Select branch **main** and folder **/(root)**, then click **Save**.
11. Wait a few minutes for publishing to finish.
12. Open:
    `https://YOUR-GITHUB-USERNAME.github.io`

## Alternative: Deploy as a normal project repository

If you use a repository name such as `task-5-github-pages`, upload the same files and enable Pages using **Settings -> Pages -> Deploy from a branch -> main -> /(root)**. The website URL will be:

`https://YOUR-GITHUB-USERNAME.github.io/task-5-github-pages/`

## Update the website
Edit the HTML or CSS, upload/commit the changed files to the same branch, and GitHub Pages will publish the update.

## Important
- The repository must be public for the free GitHub Pages workflow described in this task.
- Keep `index.html` in the repository root.
- GitHub Pages hosts static files; it does not run a Node.js/Express backend.
- The site may take a few minutes to become available after the first deployment.

## Concepts demonstrated
Git, GitHub, version control, static hosting, GitHub Pages, commits, and deployment.
