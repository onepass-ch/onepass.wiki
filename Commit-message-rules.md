> This page describes the repository's commit message conventions. 

---
Every commit message should follow this structure:

```
{type}(scope, optional): short description

longer description (optional)
```


### 1. Type

Allowed types include:

- **feat**: a new feature  
- **fix**: a bug fix  
- **docs**: documentation only changes  
- **chore**: maintenance tasks, no code logic change  
- **refactor**: code change that neither fixes a bug nor adds a feature  
- **perf**: performance improvements  
- **test**: adding or modifying tests  
- **ci**: changes to CI/CD configuration  
- **build**: changes that affect the build system or external dependencies  

### 2. Scope (optional)

- The area of the codebase affected, written in lowercase.  
- Examples: `auth`, `api`, `ui`, `docs`, `config`.  
- If not needed, you can omit it.

### 3. Short description (required)

- Written in **imperative mood** (as if giving a command).  
- No capital at the start unless it’s a proper noun.  
- No trailing period.  
- Examples:  
  - `feat(auth): add SSO login`  
  - `fix(api): handle null pointer exception`  
  - `docs: update README with setup instructions`

### 4. Longer description (optional)

- Leave an empty line before starting.  
- Written in **past tense**, explaining what was done and why.  
- Useful for providing context, motivation, or side effects.  
- Example:

```
fix(auth): resolve login redirect loop

Added a session clear step before redirect.
This ensures stale cookies are removed and prevents infinite redirects.
```

### 5. Examples
```
feat(ui): add dark mode toggle

Implemented a new switch in the settings page.
Added CSS variables to support light and dark themes.
```

```

chore: update dependencies

Upgraded lodash and axios to the latest stable versions.
Fixed one minor breaking change in axios API usage.
```

```
docs: add contributing guide

Created CONTRIBUTING.md to describe branch naming and commit rules.
```