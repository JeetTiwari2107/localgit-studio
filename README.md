# LocalGit Studio — Local-First Git Workspace

> Maintained by **Jeet Tiwari** · [Portfolio](https://jeet-tiwari-portfolio.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/jeet-tiwari/) · [GitHub](https://github.com/JeetTiwari2107)

LocalGit Studio is a desktop-friendly workspace for reviewing and managing real Git repositories while continuing to use VS Code or another editor. Git remains authoritative. Optional S3-compatible storage supports manual backups of files you select.

The application runs locally on your computer. The static project page does not access repository files or host a shared workspace.

## Features

- Open an existing Git repository or select a folder containing repositories.
- Review branches, staged and unstaged changes, diffs, recent commits, and remotes.
- Stage, unstage, commit, create and switch branches, fetch, fast-forward pull, and push.
- Edit the same working tree in VS Code or another editor.
- Back up selected large files manually to your own S3-compatible bucket, with SHA-256 verification.
- Run locally with Node.js and Git; MongoDB and Docker are not required.

## Quick start

**Requirements:** Node.js 22.12 or newer and Git 2.40 or newer.

```powershell
git clone https://github.com/JeetTiwari2107/localgit-studio.git
Set-Location localgit-studio
npm run setup
npm start -- --repo "C:\work\your-project"
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000). The server binds to loopback only. To browse repositories under a workspace folder, pass `--root` instead:

```powershell
npm start -- --root "D:\workspaces"
```

See the [step-by-step tutorial](docs/tutorial.md) for setup, development, and optional backup configuration.

To work on LocalGit Studio itself, use `npm run dev -- --repo "C:\work\your-project"` or `npm run dev -- --root "D:\workspaces"`. This starts the Vite UI and local API. `npm run build` creates the production frontend. Open the same repository folder in VS Code with **File → Open Folder** (or `code "C:\work\your-project"`). Both tools operate on the same working tree and `.git` directory.

## Git and optional S3

Git on disk is the source of truth. Git remotes handle collaboration. LocalGit Studio uses the installed Git executable for a fixed set of operations and does not ask for Git tokens. Pull is fast-forward only and push never force-pushes.

S3 is optional personal backup storage, not a Git remote or shared Git LFS service. To configure it, copy `.localgit-studio.env.example` to `.localgit-studio.env`, set the bucket and region, and use your normal AWS profile or credential provider. Never put access keys in the settings file. Backups are manual and limited to files you select. The browser never receives AWS credentials.

## Security

The app requires an explicit `--repo` or `--root`, binds to `127.0.0.1`, validates local Host/Origin requests, and protects API mutations with a per-process CSRF token. It also limits API traffic to 300 requests per minute per local client. Workspace path checks reject traversal and symlink escapes. Sensitive files cannot be staged or backed up through the app; Git subprocesses have bounded output and timeouts. Do not expose the local server through a tunnel or reverse proxy.

GitHub Actions run tests, a production build, dependency audits, a Git-history secret scan, and CodeQL analysis. Read [SECURITY.md](SECURITY.md) for vulnerability reporting and security details.

## Checks

```powershell
npm test
npm run build
npm audit --prefix backend --omit=dev
npm audit --prefix frontend
```

## Project layout

- `backend/` — loopback API, Git integration, workspace boundaries, and optional S3 backup service.
- `frontend/` — React interface and Vite configuration.
- `scripts/` — local development launcher.
- `docs/architecture.md` — runtime and data-flow overview.
- `docs/tutorial.md` — setup and usage guide.
- `projects/Vaanix/` — a separate voice-first fieldwork demo with its own run instructions and MIT license. Start it from that folder; it does not change LocalGit Studio's runtime.
- `projects/README.md` — index of standalone projects in this repository.
- `.github/workflows/` — CI, CodeQL, and secret scanning.

## License

LocalGit Studio is licensed under the MIT License; see [LICENSE](LICENSE). The separate `projects/Vaanix/` directory also includes its own MIT license. Third-party dependencies keep their own licenses.

The static project page is available at [jeettiwari2107.github.io/localgit-studio](https://jeettiwari2107.github.io/localgit-studio/).
