Deploy this project to GitHub Pages and share the live URL when done.

Follow these steps exactly:

## 1. Check prerequisites

Run these checks in parallel:
- `git --version` — must be installed
- `gh --version` — GitHub CLI; if missing, tell the user to run `! winget install GitHub.cli` then re-run this command
- `gh auth status` — must be authenticated; if not, follow the login instructions below then re-run this command

### If not logged in to GitHub CLI

Tell the user:

> You are not logged in to GitHub. Follow these steps to authenticate:
>
> **Option A — Login via browser (recommended):**
> Run the following in the prompt:
> ```
> ! gh auth login
> ```
> Then select:
> - GitHub.com
> - HTTPS
> - Yes (authenticate Git with GitHub credentials)
> - Login with a web browser
>
> A one-time code will appear — copy it, press Enter, and paste the code in the browser page that opens.
>
> **Option B — Login with a Personal Access Token:**
> 1. Go to https://github.com/settings/tokens and create a token with `repo` and `read:org` scopes.
> 2. Run `! gh auth login` and choose "Paste an authentication token" when prompted.
>
> Once logged in, re-run `/deploy_github_page`.

## 2. Initialize git repo (if needed)

Check if a git repo exists:
```
git rev-parse --git-dir
```
If it fails (not a repo), initialize one:
```
git init
git add .
git commit -m "initial commit"
```

## 3. Create GitHub repository (if needed)

Check for an existing remote:
```
git remote get-url origin
```
If no remote exists, create a new public GitHub repo and push:
```
gh repo create <project-folder-name> --public --source=. --remote=origin --push
```
Use the current folder name as the repo name.

If a remote already exists, make sure the latest changes are pushed:
```
git add .
git commit -m "deploy update" --allow-empty
git push origin HEAD
```

## 4. Configure Vite for GitHub Pages (if not already done)

Check `vite.config.ts` — if a `base` field is not set, add it so asset paths resolve correctly under the repo subdirectory:

Edit `vite.config.ts` to add `base: './'` inside `defineConfig`:
```ts
export default defineConfig({
  base: './',
  // ...rest of config
})
```

## 5. Build the project

```
npm run build
```
Confirm `build/` directory was created. Fix any errors before continuing.

## 6. Deploy to GitHub Pages via gh-pages branch

Install the `gh-pages` npm package if not already installed:
```
npm install --save-dev gh-pages
```

Deploy the `build/` folder to the `gh-pages` branch:
```
npx gh-pages -d build
```

## 7. Enable GitHub Pages in repo settings (first deploy only)

After the branch is pushed, enable Pages via the GitHub CLI:
```
gh api repos/{owner}/{repo} --method PATCH -f "has_pages=true" 2>/dev/null || true
gh api repos/{owner}/{repo}/pages --method POST -H "Accept: application/vnd.github+json" -f "source[branch]=gh-pages" -f "source[path]=/" 2>/dev/null || true
```
Replace `{owner}` and `{repo}` with the actual values from `git remote get-url origin`.

## 8. Report the URL

GitHub Pages URL format:
```
https://<owner>.github.io/<repo>/
```
Extract `<owner>` and `<repo>` from the remote URL and present the full live link to the user.

Note: GitHub Pages can take 1–3 minutes to go live after the first deploy. Tell the user to wait briefly if the page shows a 404.

If any step fails due to missing authentication, permissions, or tools, stop and clearly tell the user what to run manually.
