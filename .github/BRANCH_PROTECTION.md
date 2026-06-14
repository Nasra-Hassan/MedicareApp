# Branch Protection Configuration

This document outlines the recommended GitHub branch protection settings for the main branch.

## Steps to Enable Branch Protection

1. Go to **Settings** → **Branches** → **Branch protection rules**
2. Click **Add rule**
3. Apply the following settings for the `main` branch:

## Recommended Settings

### Basic
- ✅ **Require a pull request before merging**
  - Require approvals: `1`
  - Dismiss stale pull request approvals when new commits are pushed
  - Require code owner reviews

- ✅ **Require status checks to pass before merging**
  - Require branches to be up to date before merging
  - Status checks that must pass:
    - `Backend Tests & Quality` (ci.yml)
    - `Frontend Tests & Build` (ci.yml)
    - `Docker Build Check` (ci.yml)
    - `Integration Status` (ci.yml)

- ✅ **Require conversation resolution before merging**

- ✅ **Require commits to be signed**

## Enforcement
- Allow force pushes: ❌ (Disabled)
- Allow deletions: ❌ (Disabled)
- Restrict who can push to matching branches: (Optional - leave unchecked for flexibility)

## Implementation Notes

The CI/CD pipeline (`.github/workflows/ci.yml`) automatically:
- Runs backend tests with pytest
- Runs frontend tests with npm
- Builds Docker images
- Checks code coverage

All checks must pass before a PR can be merged to `main`.
