All code changes must go through a **Pull Request (PR)**. This ensures that every change is **reviewed**, **tested**, and **clearly documented** before merging.
## 🧩 Pull Request (PR) Guidelines
- Keep PRs **small** and focused on a single feature or bugfix.  
- Include a **descriptive title** and a **detailed description** with the following sections:  
  - **Purpose of the change**  
  - **Related issues** (e.g., `Closes #42`)  
  - **Trade-offs or known limitations**  
  - **How to test**  
- Include **unit/integration tests** where applicable.  
- Use **Draft PRs** to request early feedback on work-in-progress code.
## 🧠 Example PR
```markdown
# Title:
Add offline caching for animal sightings

# Description:
## Purpose of the change
This PR implements offline caching for animal sightings, allowing users to view their previously recorded sightings even without an internet connection. Data is cached locally on the device and synced automatically when the app reconnects.

## Related issues
Closes #57

## Trade-offs or known limitations
- Currently, only the last 50 sightings are cached to avoid storage overflow.
- Images are compressed for storage, which slightly reduces quality.
- Offline rescue alerts are not available; notifications require internet.

## How to test
1. Open the app with internet connected and add a few new sightings.
2. Turn off Wi-Fi and mobile data.
3. Verify that previously added sightings are visible in the collection and map.
4. Reconnect to the internet and confirm that new sightings sync to Firebase automatically.

```

## :skull_and_crossbones:  BAD PRs:
Below are examples of **poor Pull Requests (PRs)** that should be avoided in the workflow :
### Example 1 — No Description or Context
```markdown
# Title:
Update files

# Description:
N/A
```
### Example 2: Too large and unfocused
```markdown
# Title:
Add login, map, and offline validation features

# Description:
Big update with multiple new features.
```
###Example 3 — Poor Commit Hygiene
```markdown
# Title:
Some changes lol (might need to rewrite everything in rust https://doc.rust-lang.org/stable/book/index.html)
```
## 🧾 Small PRs
All **small or minor changes** (e.g., typos, minor refactors, or single-line bug fixes) should still go through a **Pull Request (PR)** to maintain consistency and traceability.  
These PRs require less documentation but must follow the same review and CI process before merging.

- Keep the title **concise and descriptive**, e.g.:  
 ```markdown
  Fix typo in SightingList
 ```
- Include related issues if relevant, e.g.:
```markdown
Closes #101
```
- Provide a short note on how to test, if needed.
- Follow the same workflow as larger PRs.

## 🔍 Review Workflow
All Pull Requests (PRs) must be reviewed before merging to maintain quality, consistency, and stability across the project.

- **Assign at least one reviewer** for every PR.  
- The **reviewer** is responsible for verifying:
  - **Correctness** of logic and functionality.  
  - **Readability** and **maintainability** of the code.  
  - Compliance with **code style** and **design patterns**.  
  - Proper handling of **edge cases** and **error conditions**.  

- **Review comments** must follow consistent prefixes:
  - `Important:` Critical issue — must be fixed before merging.  
  - `Question:` Request for clarification or reasoning.  
  - `Nitpick:` Minor suggestion, not blocking.  

- The **author** must:
  - Respond to every comment.  
  - Make the required changes or justify why not.  
  - Ensure CI passes before requesting approval.  
  - Request final reviewer confirmation before merging.  
