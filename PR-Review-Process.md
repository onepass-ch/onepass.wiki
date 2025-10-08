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
Add offline validation and ticket caching for events

# Description:
## Purpose of the change
This PR introduces offline caching and validation for event tickets in the OnePass app.  
Organizers can now scan and validate tickets even without an active internet connection.  
Validated tickets are stored locally and automatically synced with Firebase once the device reconnects.  
This feature improves reliability for venues with unstable connectivity.

## Related issues
Closes #42

## Trade-offs or known limitations
- Only the last 100 scanned tickets are cached locally to limit storage usage.  
- Offline validations are device-specific and not shared across multiple validator devices.  
- In rare cases of concurrent validation during offline mode, duplicate scans are reconciled on sync.  
- Event and ticket metadata updates (e.g., event cancellation) require internet access.  

## How to test
1. Open the OnePass app and sign in as an event organizer.  
2. Connect to the internet and open the **Validation** screen for a published event.  
3. Scan several valid tickets to confirm online validation works.  
4. Disable Wi-Fi and mobile data.  
5. Continue scanning tickets — each should show a temporary “Validated (Offline)” status.  
6. Reconnect the device to the internet and wait for sync to complete.  
7. Verify in Firebase that all scanned tickets have their `state` updated to `redeemed`.  
8. Open the event dashboard to confirm synced validation statistics match the number of offline scans.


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
### Example 3 — Poor Commit Hygiene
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

- **Assign at least two reviewers** for every PR.  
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
