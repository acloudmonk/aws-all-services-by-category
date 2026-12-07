# Contributing

## One service per pull request

1. Start from the latest `origin/main`. Use a branch such as `learn/aws-iam` for a lesson or `docs/learning-roadmap` for a repository-wide documentation change.
2. Copy the [lesson outline](templates/service-lesson.md) and [reference outline](templates/service-references.md) into the new service folder. Keep prerequisite services to the context needed by the lesson and link to their own material when available.
3. Link the lesson from the service entry in its `services/<category>/README.md`. Update any other category indexes that list the service to point to the same lesson. Add focused commits with descriptive messages and review the staged diff with `git diff --cached` and `git diff --cached --check`.
4. Push the feature branch and open a pull request targeting `main`. Include what the reviewer should check, how you verified the lesson and references, and how you validated any lab or scenario.
5. Resolve review feedback on the branch. A human reviews and merges the pull request into `main`. Squash merging is a good default for one lesson. [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
6. Complete the [local branch cleanup](#local-branch-cleanup) after the merge. GitHub automatically deletes the remote source branch when repository rules allow it. [Automatic branch deletion](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)

Use the IAM pilot PR to fix lesson template issues surfaced by the pilot. Once the template is approved, propose changes that affect every lesson in a separate PR.

When repository settings are available, protect `main` with pull-request-only changes and block force pushes. Require one approving review when an independent reviewer is available. Make the documentation check required after it runs reliably. Enable GitHub secret scanning and push protection where available for the repository. [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [GitHub leak prevention](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/prevent-future-leaks)

## Documentation checks

With Python 3 installed, create a local virtual environment from the repository root. GitHub Actions runs the same checks on pull requests.

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install --only-binary=:all: --no-deps -r requirements-docs.txt
.venv\Scripts\rumdl.exe check .
```

```sh
python3 -m venv .venv
.venv/bin/python -m pip install --only-binary=:all: --no-deps -r requirements-docs.txt
.venv/bin/rumdl check .
```

The checks validate Markdown formatting and internal file and heading links. Review external references separately before publishing a lesson.

## Local branch cleanup

Delete a local feature branch once its changes are complete, pushed, and merged into `origin/main` through a manually reviewed PR.

1. Confirm `git status --short` is empty and GitHub shows the PR as `MERGED` into `main`. Compare the PR head commit with the local feature branch tip to confirm the reviewed PR includes the latest local commit.
2. Run `git fetch --prune origin`, switch to `main`, and update it with `git merge --ff-only origin/main`. Confirm the PR's merge commit is reachable from the refreshed `origin/main`.
3. Delete the local feature branch with `git branch -d <feature-branch>`. If a squash or rebase merge causes `-d` to refuse, use `git branch -D <feature-branch>` only after verifying the local tip matches the merged PR head and the merge commit is in `origin/main`. Keep the branch if any of these checks are unresolved.

## Credentials and lab data

- Keep AWS API keys, secret access keys, session tokens, GitHub tokens, passwords, private keys, and local credential files out of commits, examples, screenshots, and logs. Use obvious placeholders such as `<ACCOUNT_ID>` and synthetic data. Redact real account identifiers, private endpoints, and personal data from shared output.
- Keep every exercise and validation step account-free. Use public AWS sources and fictional resources for design exercises or local simulations. Run documentation checks without AWS credentials, console sign-in, API calls, or deployments. Treat external AWS console demos as optional viewing.
- Keep generated state, downloads, and local diagnostics in ignored paths. Verify new patterns with `git check-ignore -v <path>`. Review staged content even when `.gitignore` is in place. Git continues tracking files that were already committed. [Git ignore rules](https://git-scm.com/docs/gitignore)
- If a real credential is exposed, revoke or rotate it promptly through the issuing service. Then follow the repository's sensitive data removal procedure. [Removing sensitive data from GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
