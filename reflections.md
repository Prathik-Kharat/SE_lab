# Reflection

### 1. Which issues were the easiest to fix, and which were the hardest? Why?
- **Easiest:** Formatting issues like missing blank lines, unused imports, and converting `%` formatting to f-strings. These only needed quick edits.  
- **Hardest:** Fixing the `bare except:` and `mutable default argument` issues since they required changing code logic and understanding the impact on program flow.  
- Adding proper error handling with specific exceptions also needed careful testing to avoid breaking functionality.

---

### 2. Did the static analysis tools report any false positives? If so, describe one example.
- Pylint flagged the `global` keyword as a warning, which was valid in this small script’s context but not an actual problem.  
- The code needed it temporarily to share state, so it wasn’t truly a “bug.”

---

### 3. How would you integrate static analysis tools into your actual software development workflow?
- Run **Pylint**, **Flake8**, and **Bandit** automatically in a **pre-commit hook** or during **CI/CD pipeline**.  
- Add these tools to a GitHub Actions workflow to scan every pull request before merging.  
- Use Flake8 locally while coding to maintain PEP 8 standards continuously.

---

### 4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?
- The code became more **consistent**, **secure**, and **readable**.  
- Proper error handling made the program more stable.  
- Using `with open()` and removing `eval()` increased **safety** and **maintainability**.  
- Overall, it looks cleaner, easier to understand, and ready for collaborative work.
