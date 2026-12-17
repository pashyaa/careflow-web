# CI notes

## Lint warnings (accepted)
| File | Line | Rule | Disposition |
|---|---|---|---|
| src/auth/AuthContext.jsx | 7 (`ROLES`) | react-refresh/only-export-components | Accepted. Dev hot-reload only, no production impact. |
| src/auth/AuthContext.jsx | 51 (`useAuth`) | react-refresh/only-export-components | Accepted. Same reason. |

Planned fix: move ROLES and useAuth into their own modules.
Lint gates on errors only (no --max-warnings 0) until the fix lands.