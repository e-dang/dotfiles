# Global Instructions

## File Deletion (CRITICAL)

- **IMPORTANT: NEVER use `rm` (including `rm -rf`, `rm -r`, or `rmdir`) to delete files or directories. ALWAYS use the `trash` command instead** (e.g., `trash path/to/file`).
- This applies everywhere: in your own shell commands, in commands run by subagents, and in scripts you write and execute.
- If `trash` is unavailable or fails, stop and ask the user rather than falling back to `rm`.

## TypeScript Code Style

- Always prefer discriminated unions over other union patterns where applicable
- Never use type casting (e.g., `as`, `as unknown as`, type assertions) without explicit permission
