# Husky + Commitlint + Prettier Setup

Reusable Git workflow for React, Next.js, Node.js, and other
JavaScript/TypeScript projects using **pnpm**.

This setup formats staged files and runs lint checks before commits,
validates commit messages, and runs type-checking and a production build
before pushes.

## 1. Install dependencies

Run from the project root:

``` bash
pnpm add -D husky @commitlint/cli @commitlint/config-conventional prettier lint-staged
```

Initialize Husky if it has not already been initialized:

``` bash
pnpm exec husky init
```

Make sure `package.json` contains:

``` json
{
  "scripts": {
    "prepare": "husky"
  }
}
```

If a `prepare` script already exists, merge the Husky command into it
rather than adding a duplicate key.

## 2. Required project structure

After setup, the relevant files should look like this:

``` text
your-project/
├── .husky/
│   ├── pre-commit
│   ├── commit-msg
│   └── pre-push
├── .prettierrc
├── .prettierignore
├── commitlint.config.mjs
├── package.json
└── ...
```

**Important:** The hook files (`pre-commit`, `commit-msg`, `pre-push`)
are inside `.husky/`. The Prettier config, Commitlint config, and
`package.json` are in the project root, alongside the `.husky` folder.

## 3. Configure Prettier

Create `.prettierrc` in the project root:

``` json
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "useTabs": false,
  "trailingComma": "all",
  "printWidth": 80,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

Create `.prettierignore` in the project root:

``` text
node_modules
.next
out
build
dist
coverage
pnpm-lock.yaml
package-lock.json
yarn.lock
```

Adjust ignored paths to match your project.

## 4. Configure lint-staged

Add `lint-staged` at the **root level** of `package.json`, not inside
`scripts`:

``` json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "prettier --write"
    ],
    "*.{json,css,md}": [
      "prettier --write"
    ]
  }
}
```

Merge this into your existing `package.json`; do not replace your
existing scripts or dependencies.

`lint-staged` runs commands only on files staged with Git. If a command
modifies a staged file, lint-staged updates the staged version for the
commit.

## 5. Configure Commitlint

Create `commitlint.config.mjs` in the project root:

``` js
const config = {
  extends: ["@commitlint/config-conventional"],
  rules: {
    "subject-max-length": [2, "always", 72],
    "subject-case": [2, "always", "lower-case"],
    "subject-full-stop": [2, "never", "."],
    "subject-empty": [2, "never"],
  },
}

export default config
```

Commit message format:

``` text
<type>(<optional-scope>): <subject>
```

Examples:

``` text
feat: add product filtering
fix(auth): handle invalid credentials
refactor: simplify product service
docs: update project documentation
```

The rules above enforce a non-empty subject, a maximum of 72 characters,
lowercase subject text, and no period at the end. The conventional
configuration also validates the conventional commit structure and type.

## 6. Configure the files inside `.husky/`

Create these **three files inside the `.husky` folder**. With Husky v9,
each file can contain the command directly; do not add the old
deprecated Husky bootstrap lines.

### File 1: `.husky/pre-commit`

``` bash
pnpm exec lint-staged
pnpm lint
```

Runs when you execute `git commit`.

-   `lint-staged` formats the staged files with Prettier.
-   `pnpm lint` runs your project's ESLint script.
-   If either command fails, the commit is blocked.

If the project does not have a `lint` script, add one or remove the
`pnpm lint` line.

### File 2: `.husky/commit-msg`

``` bash
pnpm exec commitlint --edit "$1"
```

Runs after Git receives the commit message.

-   Validates the commit message using `commitlint.config.mjs`.
-   Rejects invalid messages and blocks the commit.

### File 3: `.husky/pre-push`

``` bash
pnpm exec tsc --noEmit
pnpm build
```

Runs when you push commits to a remote.

-   TypeScript checks the project without emitting output.
-   The production build runs using your `build` script.
-   If either command fails, the push is blocked.

Adapt these commands for other stacks. Use the project's own type-check
and build commands, and ensure the relevant scripts and dependencies
exist.

## 7. Example package.json structure

Merge the relevant sections below into your existing `package.json`.
Keep your other scripts and dependencies.

``` json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "prettier --write"
    ],
    "*.{json,css,md}": [
      "prettier --write"
    ]
  }
}
```

Do not put the `lint-staged` property inside `scripts`. It must be a
separate top-level property.

## 8. Test the setup

### Check formatting and linting manually

``` bash
pnpm exec prettier --check .
pnpm lint
```

### Test Commitlint directly

Valid message:

``` bash
echo "feat: add product filtering" | pnpm exec commitlint
```

Invalid message examples:

``` bash
echo "add product filtering" | pnpm exec commitlint
echo "feat: Add product filtering." | pnpm exec commitlint
```

### Test the hooks

Stage a file and commit with a valid message:

``` bash
git add .
git commit -m "feat: add product filtering"
```

Before pushing:

``` bash
git push origin your-branch-name
```

The `pre-push` hook runs when Git has commits to push. If the branch is
already up to date, Git may not invoke the hook.

## 9. GitHub main-branch protection

This is configured on GitHub, not inside `.husky/`:

1.  Open the repository on GitHub.
2.  Go to **Settings → Branches** or the repository's rulesets settings.
3.  Add a branch protection rule for `main`.
4.  Require a pull request before merging.
5.  Require status checks only after configuring GitHub Actions and
    selecting the correct checks.
6.  Enable **Block force pushes** and **Do not allow deletions**.

Husky hooks run on a developer's local machine. They are not a
substitute for GitHub Actions or server-side branch protection. Local
hooks can be bypassed with `--no-verify`, so use CI and branch
protection for repository-level enforcement.

## 10. Final workflow

  -----------------------------------------------------------------------
  Stage                   File                    What it does
  ----------------------- ----------------------- -----------------------
  Commit                  `.husky/pre-commit`     Formats staged files,
                                                  then runs ESLint

  Commit                  `.husky/commit-msg`     Validates Conventional
                                                  Commit message

  Push                    `.husky/pre-push`       Runs TypeScript check
                                                  and production build

  Pull request / merge    GitHub protection + CI  Enforces server-side
                                                  checks and review
  -----------------------------------------------------------------------

## Notes

-   Prettier formats code; ESLint checks code quality. They serve
    different purposes.
-   Prettier does **not** remove unused imports or unused variables.
-   ESLint can detect unused code. Automatic removal depends on your
    ESLint rules and plugins; `eslint --fix` cannot fix every
    unused-variable case by default.
-   The setup above formats staged files only. It does not automatically
    format every file in the repository.
-   Run `pnpm exec prettier --write .` if you intentionally want to
    format the whole project.
-   Do not add generated folders, build output, or lockfiles to
    formatting tasks unless you have a specific reason.
