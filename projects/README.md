# Open-Source Projects & Technical Explorations

This directory contains standalone projects and experiments maintained by **Jeet Tiwari** (`@JeetTiwari2107`).

## Project index

| Project | Location | Focus | Status |
| :--- | :--- | :--- | :--- |
| **LocalGit Studio** | [`/`](../) | Local-first Git workspace alongside VS Code, with optional S3 backups | Active |
| **Vaanix** | [Repository](https://github.com/JeetTiwari2107/Vaanix) | Voice-first daily-entry demo for community workers in India | Active |
| *Upcoming projects* | [`./<project-name>/`](./) | Open-source tools, AI/data experiments, and utilities | Planned |

## Project structure

For each new project under `projects/<project-name>/`, include documentation and clear setup instructions. Keep project-specific dependencies, tests, and environment examples in that project folder. Never commit real `.env` files, API keys, or tokens.

```text
projects/<project-name>/
├── README.md
├── LICENSE            # Only when the project uses a different license
├── .gitignore
├── .env.example
├── src/
└── tests/
```

## Before adding a project

- [ ] Document setup, usage, and architecture in `README.md`.
- [ ] Check that no secrets or real `.env` files are included.
- [ ] Add tests or practical verification steps.
- [ ] Update this project index and the root [`README.md`](../README.md).
- [ ] Keep third-party license notices with the project that uses them.
