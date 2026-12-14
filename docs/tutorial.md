# LocalGit Studio Tutorial

This guide walks through running LocalGit Studio with an existing Git repository. The app runs locally and does not upload your working tree.

## Requirements

- Node.js 22.12 or newer
- Git 2.40 or newer

## Install and start

Clone the public repository, install its dependencies, and start the app with the path to a repository you own:

```powershell
git clone https://github.com/JeetTiwari2107/localgit-studio.git
Set-Location localgit-studio
npm run setup
npm start -- --repo "C:\work\your-project"
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000) in your browser. The server binds to loopback on your computer. To browse repositories inside one workspace directory, start it with `--root` instead:

```powershell
npm start -- --root "D:\workspaces"
```

Use either `--repo` or `--root`; choose a directory you intend to work with.

## Review and manage a repository

Select the repository or workspace you want to work in. Use the interface to review the current branch, working tree changes, staged changes, diffs, recent commits, and remotes. Stage and unstage files deliberately, review the staged diff, then enter a commit message to commit. Branch creation and switching, fetch, fast-forward-only pull, and push use the Git installation on your computer.

The selected directory remains a normal Git working tree. You can open the same folder in VS Code or another editor; saved edits appear in the working tree.

## Develop LocalGit Studio

To run the Vite interface and local API with a repository selected, use:

```powershell
npm run dev -- --repo "C:\work\your-project"
```

Or use `npm run dev -- --root "D:\workspaces"` for a workspace directory. Build the frontend with `npm run build`. Run the project checks with `npm test`.

## Optional S3 backups

S3-compatible storage is optional and is for manual personal backups of selected files. Copy `.localgit-studio.env.example` to `.localgit-studio.env` and set the bucket and region. Use your normal AWS profile or credential provider; do not add access keys to the settings file. The browser does not receive AWS credentials. Git remotes remain the collaboration mechanism.

## Safety notes

- The app requires an explicit `--repo` or `--root` and listens on `127.0.0.1`.
- Do not expose the local server through a tunnel or reverse proxy.
- Keep real `.env` files, keys, and tokens out of Git.
- Review changes before staging, committing, or pushing.

For runtime and data-flow details, see [architecture.md](architecture.md). For the project overview and checks, see the [README](../README.md).
