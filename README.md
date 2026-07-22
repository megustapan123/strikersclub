# Strikers Club Atlas

Unofficial community reference for Strikers Club.

## Publish with GitHub Pages

1. Create a new empty GitHub repository, for example `strikersclub`.
2. In the GitHub repository settings, open **Pages** and set the source to **GitHub Actions**.
3. In this folder, run the following commands, replacing `YOUR-USER` with your GitHub username:

```powershell
git add .
git commit -m "Publish Strikers Club Atlas"
git remote add origin https://github.com/YOUR-USER/strikersclub.git
git push -u origin main
```

GitHub will publish the site after the workflow finishes. The public address will be:

```text
https://YOUR-USER.github.io/strikersclub/
```

## Adding gameplay clips

Place source videos that you own or are allowed to republish in `assets/source/`. For each clip, include the source filename and desired start/end timestamp. The finished clips can then be optimized and added to the relevant guide pages.