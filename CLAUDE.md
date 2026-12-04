# afrisinc-web — platform dashboard

React 18 + TypeScript + Vite frontend. Package manager: **pnpm**.

## Coding standards (required)

Before generating, modifying, refactoring, or reviewing any code in this repo, load the
`frontend-code-standards` skill (`.claude/skills/frontend-code-standards/SKILL.md`) and follow it,
along with its verified project map in `references/project-conventions.md`.

## Verification

```bash
pnpm type-check   # must pass
pnpm lint         # must not add new errors
pnpm build        # must succeed for non-trivial changes
pnpm format
```

There is no test framework configured. Do not add test files that cannot run.
