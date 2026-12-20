# Public Repository Publication Rules

## Core rule

This repository is public. Every file, commit, issue, and discussion must be treated as information that anyone can read, copy, index, and preserve.

If information would be inappropriate to publish openly, do not add it here.

## Never publish

- Passwords, API keys, access tokens, private keys, session cookies, or recovery codes.
- `.env` files or configuration files containing secrets.
- Personal identifiers, home or precise location details, private contact information, or identity documents.
- Financial, banking, payroll, debt, or account information.
- Private academic, employment, medical, or relationship records.
- Private messages, full chat transcripts, or screenshots containing personal information.
- Private customer data, proprietary company information, or data that the contributor is not authorized to disclose.
- Database dumps, logs, or sample datasets containing real personal or confidential information.

## Safe collaboration practices

- Share technical summaries rather than private conversation history.
- Use synthetic or properly anonymized examples and test data.
- Use environment variables or a secrets manager for credentials.
- Provide an `.env.example` containing placeholder values only, never working secrets.
- Review staged files and diffs before every commit.
- Check filenames, document metadata, screenshots, logs, and code comments for accidental disclosure.
- Share only the minimum context required for the task.

## Suggested .gitignore entries

Use a project-appropriate `.gitignore`. At minimum, consider:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
secrets/
__pycache__/
*.py[cod]
.venv/
venv/
node_modules/
dist/
build/
.DS_Store
Thumbs.db
```

Review these patterns before use; adapt them to the project's actual build and deployment needs.

## If a secret is exposed

1. Revoke or rotate the credential immediately. Deleting the file in a later commit does not make the exposed secret safe.
2. Review access logs and affected services where possible.
3. Remove the secret from repository history using an appropriate history-rewrite process.
4. Check forks, caches, logs, and other copies; assume exposure may persist.
5. Do not paste the exposed value into an issue or conversation while reporting it.

## Before publishing a change

- [ ] The change contains no credentials or private configuration.
- [ ] No personal or confidential information is included.
- [ ] Example data is synthetic or authorized for publication.
- [ ] Screenshots, logs, and metadata have been reviewed.
- [ ] The diff contains only intended changes.
- [ ] Documentation does not claim unverified tests or capabilities.

When uncertain, keep the material out of this public repository and ask the project owner to review it privately.
