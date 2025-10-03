# Branch & Commit Message Rules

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

