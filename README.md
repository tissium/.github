# TISSIUM on GitHub

Internal guide for members of the organisation: what lives where, and how we work.

## Repositories

| Repository | What it holds | Admins |
|---|---|---|
| [product-dev-poc](https://github.com/tissium/product-dev-poc) | R&D proofs of concept from Product Development, such as the MIS Light beam simulator | _to be named_ |
| [commercial-ops-automations](https://github.com/tissium/commercial-ops-automations) | Backup and runbooks for US commercial operations automations | Yann, Franck |
| [ai-artifacts-backup](https://github.com/tissium/ai-artifacts-backup) | Off-platform backup of Claude apps and dashboards | Yann, Franck |
| [sandbox](https://github.com/tissium/sandbox) | Non-production and proof-of-concept code, open to various users | _to be named_ |
| [ai-artifacts-backup-test](https://github.com/tissium/ai-artifacts-backup-test) | Test copy for the backup job | _to be named_ |
| [.github](https://github.com/tissium/.github) | **Public** organisation profile | _to be named_ |

## Ground rules

1. **No secrets in Git.** No passwords, API keys or tokens, including in history.
2. **No data in Git.** No patient or personal data, and no business exports. Data stays in approved storage such as Box.
3. **Private by default.** Creating or switching a repository to public needs an admin's approval. Anything in `.github` is visible to everyone.
4. **Change through a branch and a pull request.** Do not push straight to `main`. Automated backup jobs are the exception.
5. **Never edit generated or exported files by hand.** Change the source and run the script again.
6. **This is not the QMS.** Code here is not a controlled record unless it has been through the relevant quality process.

## Starting a new repository

- Check whether `sandbox` is enough. Use a new repository when the project has an owner and will be maintained.
- Name it in lowercase with hyphens, for example `team-purpose`.
- Add a `README.md` that says what it does, who owns it and how to run it.
- Add a `.gitignore` before the first commit.
- Add it to the table above.

## Working on a project

- Read the project's `README.md` and, if present, `CONTRIBUTING.md` first. Project rules take precedence over this page.
- Keep your local clone outside OneDrive, which can damage Git history.
- Make one commit per change, and say why in the message.
- In repositories that hold several projects, include the project name in tags, for example `mis-light-simulator-V1-1`.

## Access and help

- **To get access:** ask Yann or Franck, giving your GitHub username and the repository you need.
- **If you committed a secret:** revoke it straight away, then tell an admin. Deleting the file does not remove it from history.
