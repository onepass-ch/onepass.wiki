> This page describes the repository's branch naming and commit message conventions. These rules are considered stable and do not change frequently.

---

## Branch Naming Rules

**Basic format**

```
$(issue-number)-$(issue-title)
```


**Requirements**

1. Every branch must start with the associated Issue number. If no Issue exists, create one first.  
2. `issue-number` should only be digits, without `#`. Example: `123`.  
3. `issue-title` must use **kebab-case** (lowercase, words separated by `-`), removing spaces, punctuation, and special characters.  
4. Keep total length ≤ 60 characters; truncate long titles if needed.  
5. Allowed characters: `a–z`, `0–9`, `-`, `/`. Avoid spaces, underscores, uppercase, non-ASCII characters, and special symbols.

**Good examples**

- `123-fix-login-redirect-loop`  
- `245-add-bulk-import-api`  
- `308-update-user-settings-ui`

**Bad examples (and why)**

- `#123 fix login` (contains `#` and spaces)  
- `123_FixLogin` (underscores and inconsistent casing)  
- `123-修复登录问题` (non-ASCII characters, poor cross-platform support)

**Optional prefixes**

If you want to classify branches by type, add a prefix before the title, still starting with the issue number:

```
$(issue-number)-feature-$(issue-title)
$(issue-number)-bugfix-$(issue-title)
$(issue-number)-chore-$(issue-title)
```

Example: `512-feature-export-csv`

**Regex suggestions**

- Basic format:
```
^[0-9]+-[a-z0-9]+(?:-[a-z0-9]+)*$
```

- With optional type prefix:
```
^[0-9]+-(feature|bugfix|chore|docs|test)-[a-z0-9]+(?:-[a-z0-9]+)*$
```

**Common Git commands**

```bash
# Create a new branch from main
git checkout -b 245-add-bulk-import-api origin/main

# Push and set upstream
git push -u origin 245-add-bulk-import-api
```

### Why this matters

- You immediately know what the branch is about and which Issue it belongs to.

- Easy to find with shell autocompletion (git checkout 245-<Tab>).

- Strong traceability to issues and tickets.