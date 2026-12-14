# David Adesokan — Portfolio Starter

A simple, static portfolio website built with **HTML and CSS**. It does not require Python, Node.js, a database, or a web framework.

## 1. Preview the website
1. Unzip this folder.
2. Open the `david-adesokan-portfolio` folder.
3. Double-click `index.html`. It should open in your browser.
4. If you edit the files, refresh the browser to see the changes.

## 2. Start tracking it with Git
Open Terminal and move into this folder. For example, if it is in Downloads:

```bash
cd ~/Downloads/david-adesokan-portfolio
git init
git status
git add .
git commit -m "Create my starter portfolio website"
```

What those commands do:
- `git init` starts a Git repository in this folder.
- `git status` shows Git what it sees.
- `git add .` stages the files for the next snapshot.
- `git commit` records that snapshot in your local Git history.

## 3. Practise making a change
Ask an AI assistant to help you change one small thing in `index.html` or `style.css`. Save the file, then run:

```bash
git status
git diff
```

`git diff` shows unstaged edits line by line. Lines beginning with `-` were removed; lines beginning with `+` were added.

When you are happy with the change:

```bash
git add .
git diff --staged
git commit -m "Update portfolio introduction"
git log --oneline
```

## 4. Before publishing
- Replace the LinkedIn placeholder URL in `index.html` with your actual profile URL.
- Review every statement and update it as your training progresses.
- Add only projects you have actually completed. Label works in progress honestly.
- Think carefully before publishing personal contact details. This starter intentionally does not publish your phone number, email address, or street address.
- The Google Fonts import requires an internet connection; the page still works with fallback fonts if unavailable.

## 5. Publish later with GitHub Pages
Once you have reviewed the page and created a GitHub repository, you can push this project and enable GitHub Pages for the repository. GitHub Pages can host this static HTML/CSS website.

## Suggested next steps
1. Make the page yours and check the wording.
2. Learn `git status`, `git diff`, `git add`, `git commit`, and `git log` by using them repeatedly.
3. Push it to GitHub.
4. Publish with GitHub Pages.
5. Add your first real Linux or AWS lab only after you complete it.
