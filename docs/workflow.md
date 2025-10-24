# 🔄 Git Workflow Documentation

## Branching Strategy
1. `main` — Production-ready, stable branch.
2. `dev` — Development and integration branch.
3. `feature/*` — Used for new feature development.

## Workflow Example
```bash
# Create dev branch
git checkout -b dev
git push -u origin dev

# Create a feature branch
git checkout -b feature/setup

# Make changes
git add .
git commit -m "Added setup documentation"

# Push feature branch
git push -u origin feature/setup
```

## Merging via Pull Request (PR)
- Create PR from `feature/setup` → `dev`
- Review and merge after testing
- Later create PR from `dev` → `main`

## Version Tagging
```bash
git tag -a v1.0 -m "Initial version of DevOps Git project"
git push origin v1.0
```
