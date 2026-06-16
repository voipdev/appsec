# How to get this into your Git host

A complete local Git repository has been initialized and committed (branch `main`, one commit, with history). It is delivered two ways. Use either.

## Option A: the .zip (folder with .git inside)

1. Unzip `codeguard-platform-spec-repo.zip`. You get a `cg-repo/` folder that is already a Git repo.
2. Rename it if you like, then point it at your remote and push:

```bash
cd cg-repo
git remote add origin git@github.com:<org>/codeguard-dashboard.git
git push -u origin main
```

## Option B: the .bundle (single clone-able file)

A Git bundle is a single file that behaves like a remote. Clone from it, then push to your host:

```bash
git clone codeguard-platform-spec.bundle codeguard-dashboard
cd codeguard-dashboard
git remote set-url origin git@github.com:<org>/codeguard-dashboard.git
git push -u origin main
```

(`git clone` sets `origin` to the bundle path; `set-url` repoints it at your real remote.)

## Creating the empty remote first

If the remote repo does not exist yet, create it (no README/license, so history stays clean), then run the push above. With the GitHub CLI:

```bash
gh repo create <org>/codeguard-dashboard --private --source=. --remote=origin --push
```

## Notes

- Author identity on the initial commit is a placeholder (`CodeGuard <you@example.com>`). Reset it before pushing if you want your own identity on the first commit:
  ```bash
  git commit --amend --reset-author -m "Initial commit: CodeGuard dashboard spec, plan, and reference mockup"
  ```
- `.gitignore` excludes node_modules, build output, and any `.env`/key files for when implementation lands.
- I cannot create the remote or push for you: that requires your credentials and authorization. These commands run on your machine where you control access.
