# QINET experiment map

An interactive Source → Channel → Receiver hierarchy of the experiment, served as a static page on GitHub Pages. Hardware blocks hold datasheets, which you can upload, open and remove from the page itself.

## What's in this folder

| Path | What it is |
| --- | --- |
| `index.html` | The whole page. The block structure is the `TREE` list near the top of the script. |
| `datasheets/manifest.json` | Index of uploaded datasheets. The page maintains it; you don't need to edit it by hand. |
| `datasheets/<key>/<file>` | The datasheet files, one folder per hardware block. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Publish on GitHub Pages

This repository deploys with the workflow in `.github/workflows/static.yml`: every push to `main` (including each datasheet upload made from the page) uploads the whole repository and redeploys the site, usually within a minute or two. In **Settings → Pages**, the source must be **GitHub Actions**.

**The site is public.** A GitHub Pages site can be reached by anyone on the internet, even when the repository is private, unless the organization uses GitHub Enterprise Cloud with private Pages. Serving Pages from a private repository also requires a paid plan. Treat everything on the map and in `datasheets/` as public.

## Upload datasheets from the page

The page commits files to its own repository through the GitHub API. That needs a token, which only you hold:

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Set **Resource owner** to whoever owns the site repository. If that's an organization, the organization may need to approve the token.
3. Under **Repository access**, choose **Only select repositories** and pick the site repository.
4. Under **Repository permissions**, set **Contents** to **Read and write**. GitHub adds read-only Metadata automatically.
5. Give the token an expiry date, then generate it.
6. On the site, press **Connect GitHub** in the Datasheet library and paste the token.
   - With **Remember on this browser** ticked, the token stays in this browser's local storage until you press Disconnect.
   - With it unticked, the token is forgotten when you close the tab.

Each upload or removal is a single commit that changes the file and `manifest.json` together. A new file shows up at the site address once GitHub Pages redeploys, usually within a minute or two. Until then, the page links to the file on github.com instead.

GitHub warns about files over 50 MB and rejects files over 100 MB.

## Settings

The `CONFIG` line at the top of the script in `index.html` holds the repository settings:

- **`owner` and `repo`:** leave them empty and the page works them out from its `github.io` address. Fill them in only if you put the site on a custom domain.
- **`branch`:** leave it empty to use the repository's default branch (`main`), which is the branch the workflow deploys.
- **`dir`:** the folder that holds the datasheets.

## Add or rename hardware blocks

- **Add a datasheet slot to a block:** give the block a `ds` key in `TREE`, using lowercase letters and hyphens, for example `ds:'tia'`. That key is also the block's folder name under `datasheets/`.
- **Rename a block:** changing its display name (`n`) is safe.
- **Change a block's `ds` key:** this cuts the block off from its existing files. To reconnect them, rename both the folder and the matching key in `manifest.json`.
