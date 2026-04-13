# CLAUDE.md

## Project

This is a Race for Impact (RFI) repository under the High Impact Athletes (HIA) GitHub organisation.

For organisational and product context, see `CONTEXT.md` in this repo.

## Git workflow

- Production branch: `main`
- `main` is protected by an org-level ruleset. You cannot push directly to it.
- Always create a feature branch, commit there, and open a PR.
- Branch naming: `claude/{short-description}` or `feat/{short-description}`
- PRs require 1 approval before merging.
- The `platform` team has bypass permissions for emergencies only.

## Working with this repo

- Run `npm install` before building (unless otherwise noted below).
- Run `npm run build` to verify your changes compile.
- Run `npm run dev` for local development if available.
- Do not commit `.env` files, API keys, or secrets.
- Do not modify `package-lock.json` manually.
- If the project uses Cloudflare Pages, the build output directory is `dist` unless otherwise specified.

## Code standards

- Use TypeScript where the project supports it.
- Use Tailwind for styling where the project supports it.
- Keep components small and single-responsibility.
- Prefer named exports.
- No `any` types unless unavoidable and commented.

## What not to do

- Do not push to `main` directly.
- Do not delete branches that have open PRs.
- Do not install new dependencies without justification in the PR description.
- Do not commit build artifacts (`dist/`, `node_modules/`, `.cache/`).
