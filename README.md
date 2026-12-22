# Rig on GitHub Pages

Upload the contents of this folder to the root of your GitHub repository, including the hidden `.github` folder. In the repository’s **Settings → Pages**, select **GitHub Actions**, then push to `main` to run the included deployment workflow.

The home page opens with the Mathos number puzzle. Select **Continue to Rig** to use the search and games library. DuckDuckGo Instant Answers appear in Rig when available, and full results open in a regular browser tab.

To open the original Rig locally, extract the ZIP and open `index.html` in Edge or Chrome. **Open Rig.cmd** launches the same page on Windows.

When a game is open, click **Exit** to return to the games library.

```text
RigCDN-GitHub/
├── index.html
├── assets/                 Scripts, styles, and the Rig icon
├── games/                  Folders for your own games
├── etc/                    Public notes and project extras
└── .github/workflows/      GitHub Pages deployment
```

Upload `mathos.svg` to the repository root to share the static puzzle preview through jsDelivr. The interactive puzzle is on the GitHub Pages site.

Use `games/` for your own browser game files and `etc/` for project extras. See the README inside each folder.
