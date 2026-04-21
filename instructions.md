# Global Project Instructions & Code Style

As this project guarantees a final submission for a college course, the underlying code must reflect the practical, clean work of a student. The code should explicitly avoid traits that indicate AI generation.

## 1. No Docstrings
- Do not add standard module-level, class-level, or function-level docstrings (e.g., `"""This function does X"""`).
- Keep function definitions plain and directly dive into the logic.

## 2. No Emojis
- Do not use emojis anywhere in the scripts, filenames, markdown files, notebooks, or console outputs.

## 3. Strict Commenting Rules
- Avoid long, narrative, or theoretical comments explaining "how" or "why" an algorithm works.
- Code should be predominantly self-explanatory via reasonable variable names.
- If a comment is absolutely necessary, keep it short and inline using the `#` symbol.

## 4. No Decorative Print Statements
- Do not print decorative separation lines in the console. 
- **Avoid:** `print("============================")` or `print("--- Starting Training ---")`
- Keep terminal output strictly factual and limited.
- **Acceptable:** `print("RMSE:", error_value)`

## 5. Basic Clean Code Architecture
- Adopt a simple standard scripting code style.
- Refrain from extreme over-engineering, such as unnecessarily complex abstract base classes, overly verbose object-oriented wrappers around simple pandas functions, or advanced pattern matching.
- Procedural code and standard sequential function calls are preferred.
- Focus on logical, readable, clean standard Python PEP-8 styling. 
