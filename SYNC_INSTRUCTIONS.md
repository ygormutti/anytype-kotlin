# Sync Instructions

The upstream repository has a large number of changes (>1100 files, >700 commits) that exceed the modification limits of this sandbox environment.
Attempts to push directly to the remote timed out.

To synchronize your fork's `main` branch with `upstream/main`, please run the following commands in your local terminal:

```bash
git remote add upstream https://github.com/anyproto/anytype-kotlin.git
git fetch upstream
git push origin upstream/main:main --force
```

This will make your fork identical to the upstream main branch.
