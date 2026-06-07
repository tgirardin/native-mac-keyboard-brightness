# Publishing Checklist

## 1. Create the GitHub repository

Suggested repository name:

```text
native-mac-keyboard-brightness
```

Suggested description:

```text
Restore keyboard brightness controls on M-series Macs with native macOS hidutil mappings.
```

## 2. Push the local project

```bash
git init
git add .
git commit -m "Create native Mac keyboard brightness guide"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/native-mac-keyboard-brightness.git
git push -u origin main
```

## 3. Enable GitHub Pages

In the GitHub repository:

- Open Settings
- Open Pages
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/root`
- Save

GitHub will give you a URL like:

```text
https://YOUR_USERNAME.github.io/native-mac-keyboard-brightness/
```

## 4. Publish the social posts

- Use `posts/reddit.md` for Reddit.
- Use `content/article.md` for Dev.to, Medium, or GitHub Gist.
- Replace placeholder links with the GitHub Pages URL.

