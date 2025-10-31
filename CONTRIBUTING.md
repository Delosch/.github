# DELOSCH TECHNOLOGIES: Git Workflow \& Branching Conventions

### 1.Introduction

This document defines the official Git branching model and workflow for DELOSCH TECHNOLOGIES repositories, and following it is mandatory to ensure code quality, clean history, and effective collaboration across all team members.

### Main branches

These are permanent, long-lived branches; direct commits are forbidden and all merges must be via Pull Requests.

#### production ( alias main)

- Purpose: Represents the live, stable, production-ready code used by customers.
- Source: Merged only from staging after successful pre-production testing.
- Deployment: Triggers the production deployment.


#### staging

- Purpose: Pre-production environment mirroring production plus the next set of features ready for final QA.
- Source: Merged from development when a set of features is complete and stable.
- Deployment: Triggers deployment to the staging server (e.g., staging.hrtek.app).


#### development

- Purpose: Primary integration branch where completed feature branches are merged; should always build but may include incomplete features not yet ready for staging.
- Source: Merged from feature branches.
- Deployment: Optional deployment to a development/testing server (e.g., dev.hrtek.app).


### Temporary branches

These branches are used for individual tasks and are deleted after merging.

- Branch naming convention: `<type>/<ticket-id>/<short-description>`
- `<type>`: `feature`, `fix`, `refactor`, `docs`
- `<ticket-id>`: Optional but recommended (e.g., `HR-123`)
- `<short-description>`: 2–5 words, hyphen-separated

Examples:

- `feature/HR-123/add-user-login-form`
- `fix/HR-124/correct-auth-token-expiry`
- `refactor/remove-legacy-api-route`


### Standard workflow

This is the required process for all developers and interns.

#### Step 1: Get the task

A task is assigned (e.g., “Create a new ‘Reset Password’ API endpoint”).

#### Step 2: Create a new feature branch

Ensure your local development branch is up to date:

```bash
git checkout development
git pull origin development
```

Create your new feature branch from development:

```bash
git checkout -b feature/HR-125/add-reset-password-api
```


#### Step 3: Work and commit

Make code changes on the feature branch and commit frequently with clear, descriptive messages.

```bash
git add .
git commit -m "feat: add /auth/reset-password endpoint structure"
```


#### Step 4: Push your branch

When your feature is complete and tested locally, push your branch:

```bash
git push -u origin feature/HR-125/add-reset-password-api
```


#### Step 5: Open a Pull Request

- Open a new PR in the repository.
- Base branch: `development`.
- Compare branch: your feature branch (e.g., `feature/HR-125/add-reset-password-api`).
- Fill out the PR template with a clear title and description explaining what, why, and how to test.
- Assign reviewers such as a senior developer or team lead.


#### Step 6: The “First Test” (Code review)

- Automated tests: CI/CD runs linting and unit tests on the PR; merging is blocked if checks fail.
- Manual review: A senior developer reviews logic/style/best practices, may pull the branch locally to test, and can request changes via comments.
- Iterate: Address feedback with additional commits pushed to the same branch; the PR updates automatically.


#### Step 7: Merge to development

Once approved and all checks pass, a senior developer merges into `development` and the feature branch can be deleted.

### Promoting code (team leads)

- development → staging: When a stable set of features is ready for QA, open a PR from `development` into `staging`, review, merge, and deploy to staging for final testing.
- staging → production: After full testing and approval, open a PR from `staging` into `production` to trigger the production deployment.


### Commit message conventions

Use Conventional Commits to keep history readable and enable automated versioning.

```
- Format: `<type>: <subject>`  
```

- `feat`: A new feature (e.g., `feat: add user profile page`)
- `fix`: A bug fix (e.g., `fix: prevent crash on invalid login`)
- `docs`: Documentation changes (e.g., `docs: update git workflow`)
- `style`: Code style changes (e.g., `style: run prettier on auth files`)
- `refactor`: Code change that neither fixes a bug nor adds a feature (e.g., `refactor: simplify user service logic`)
- `test`: Adding or correcting tests (e.g., `test: add unit tests for login service`)
- `chore`: Build process or tooling changes (e.g., `chore: update node dependencies`)
<span style="display:none">[^1]</span>

<div align="center">⁂</div>


