# Contributing to LocalGit Studio

Thank you for your interest in contributing. This repository contains LocalGit Studio and a structured collection of standalone projects.

## Ways to contribute

1. Improve LocalGit Studio at the repository root.
2. Add or improve a standalone project under [`projects/<project-name>/`](./projects/README.md).
3. Report bugs or suggest features using the templates in `.github/ISSUE_TEMPLATE/`.

## Adding a project

1. Create a lowercase `kebab-case` directory under `projects/`.
2. Include a `README.md` with purpose, prerequisites, setup, and usage. Add a `.gitignore`, tests, and a documented `.env.example` when needed. Never commit real `.env` files, credentials, keys, or tokens.
3. Add the project to [`projects/README.md`](./projects/README.md) and the project table in the root [`README.md`](./README.md).
4. Include license notices for the project and its dependencies.

## Pull request workflow

1. Create a focused branch such as `feat/<short-name>` or `fix/<short-name>`.
2. Keep changes documented and run relevant tests and linters.
3. Complete the Pull Request template checklist.

## Community and security

- Follow the [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
- To report a security vulnerability, follow [`SECURITY.md`](./SECURITY.md) instead of opening a public issue.
