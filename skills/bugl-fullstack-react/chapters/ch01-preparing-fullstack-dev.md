# Chapter 1: Preparing for Full-Stack Development

## Core Idea
Set up a reproducible full-stack React dev environment with VS Code, Vite, and a quality-enforcement toolchain (ESLint, Prettier, Husky, lint-staged, commitlint) so consistent style and best practices are enforced automatically before every commit.

## Key Concepts
- **Full-stack integration focus**: This 3rd edition emphasizes integrating frontend with backend (plus testing and deployment) over UI/UI-libraries like MUI.
- **Vite**: Modern frontend tooling that natively serves ES modules (ESM) instead of pre-bundling; fast dev server, minimal config.
- **ESLint**: Static analyzer enforcing coding best practices (catches mistakes/dead code).
- **Prettier**: Opinionated code formatter handling style/formatting only.
- **eslint-config-prettier**: Disables ESLint's style rules so Prettier owns formatting (avoids conflicts).
- **Husky**: Manages Git hooks (e.g., pre-commit) so checks run before code is committed.
- **lint-staged**: Runs linters/formatters only on staged files during the hook.
- **commitlint**: Lints commit messages against Conventional Commits (`type(scope): description`).
- **Version pinning**: All packages pinned to fixed versions for reproducibility.

## Techniques & Steps
- **Bootstrap a Vite React project**: `npm create vite@5.0.0 .` (period = current folder) → install create-vite (`y`) → select React → select JavaScript → `npm install` → `npm run dev`. Alternatives: `yarn create vite`, `pnpm create vite`.
- **Set up ESLint + Prettier**: install dev deps → write `.prettierrc.json` → enable "format on save" + set Prettier as default formatter in VS Code **Workspace** settings (saved to `.vscode/settings.json`) → write `.eslintrc.json` → create `.prettierignore` and `.eslintignore` (both ignore `dist/`; `.eslintignore` also `vite.config.js`).
- **Add a lint script**: `npm pkg set scripts.lint="eslint src"`; auto-fix with `npx eslint src --fix`.
- **Set up Husky + lint-staged**: install deps → add `lint-staged` config to package.json → `git init` → initial commit of `package.json` only → `npm pkg set scripts.prepare="husky install"` → `npm run prepare` → `npx husky add .husky/pre-commit "npx lint-staged"`.
- **Set up commitlint**: install `@commitlint/cli` + `@commitlint/config-conventional` → create `.commitlintrc.json` → `npx husky add .husky/commit-msg 'npx commitlint --edit ${1}'`.

## Code Examples
```json
// .prettierrc.json
{
  "trailingComma": "all",
  "tabWidth": 2,
  "printWidth": 80,
  "semi": false,
  "jsxSingleQuote": true,
  "singleQuote": true
}
```
- **What it demonstrates**: A concrete shared Prettier style config; `trailingComma: "all"` minimizes diff noise in Git.

```json
// .eslintrc.json (key parts)
{
  "root": true,
  "env": { "browser": true },
  "parserOptions": { "ecmaVersion": "latest", "sourceType": "module" },
  "extends": ["eslint:recommended", "plugin:react/recommended",
    "plugin:react/jsx-runtime", "plugin:jsx-a11y/recommended", "prettier"],
  "settings": { "react": { "version": "detect" } },
  "overrides": [{ "files": ["*.js", "*.jsx"] }]
}
```
- **What it demonstrates**: `prettier` is last in `extends` to disable conflicting style rules; React version auto-detected.

```json
// package.json lint-staged
"lint-staged": { "**/*.{js,jsx}": ["npx prettier --write", "npx eslint --fix"] }
```
- **What it demonstrates**: Auto-format and auto-fix only staged JS/JSX on commit.

## Reference Tables / Commands & APIs
| Item | Value |
|---|---|
| Node.js / Git / VS Code | v20.10.0 / v2.43.0 / v1.84.2 |
| Dev deps | `prettier@3.1.0 eslint@8.54.0 eslint-plugin-react@7.33.2 eslint-config-prettier@9.0.0 eslint-plugin-jsx-a11y@6.8.0` |
| Hooks | `husky@8.0.3 lint-staged@15.1.0 @commitlint/cli@18.4.3 @commitlint/config-conventional@18.4.3` |
| VS Code extensions | Docker, ESLint, Prettier, MongoDB for VS Code |
| Conventional commit types | `fix, feat, refactor, build, ci, docs, perf, style, test` |
| `npx` | Runs npm-package binaries (installed or remote) as in package.json scripts |
| `--save-dev` | Installs as devDependency (not shipped in deployed/container builds) |

## Anti-patterns
- **Letting ESLint and Prettier both manage formatting**: Causes rule conflicts; always extend `prettier` last to delegate style to Prettier.
- **Committing on the initial commit expecting lint-staged to run**: lint-staged does not execute on the very first commit—commit `package.json` first.

## Key Takeaways
1. Pin every package version for reproducible setups; chase latest only on new projects with a migration plan.
2. Save formatter/linter settings to **Workspace** (`.vscode/settings.json`) so the whole team inherits them.
3. ESLint = correctness/best practices; Prettier = formatting—keep their responsibilities separate.
4. Husky + lint-staged make passing lint/format a non-bypassable precondition to committing.
5. Conventional commit messages (`type(scope): description`) keep history scannable; enforce with commitlint.
6. If Husky can't find `.git` after cloning, run `git init` in the chapter folder.

## Connects To
- **Ch 2**: This Vite/ch1 folder is copied to start the Node.js + MongoDB backend exploration.
- **Ch 3**: The ESLint config's `browser` env is later swapped for `node`/`es6` when the folder becomes a pure backend.
