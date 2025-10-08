These rules ensure smooth collaboration, minimize merge conflicts, and maintain a stable shared codebase.

---

### ⚙️ General Rules
- **Always pull the latest `main` branch** before pushing your changes.  
- **Never merge or pull other developers’ feature branches** into your own.  
  - If you need their updates, wait until their PR is merged into `main`.  
- **Announce major merges** in the team group chat before executing them.  
- **Explain key changes** directly in PR comments for transparency.  
- **Avoid force pushes** on shared branches to prevent overwriting others’ work.  

---

### Handling Merge Conflicts
- **Resolve conflicts locally** whenever possible.  
- If the conflict is **complex**, notify the team in chat and schedule a short sync to resolve it together.  
- After resolving, **test all affected code paths** to ensure functionality remains intact.  

---

### 🚨 Critical Changes
- Any modification to **shared modules or core architecture** must be **reviewed and validated** by at least one teammate before merging.  
- **Document architectural decisions** or workflow changes in the project wiki or PR description to keep everyone aligned.  
