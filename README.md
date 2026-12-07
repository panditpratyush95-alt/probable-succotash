# Automation Agent v1 download site

This folder is a self-contained static website for **Automation Agent v1**.

- Entry page: `index.html`
- Styles: `assets/styles.css`
- Page behavior: `assets/app.js`
- Download: `downloads/v1/automation-agent-v1.zip`
- Checksum: `SHA256SUMS.txt`

## Publish

Copy this folder to the root of a dedicated GitHub Pages repository, or retain its folder name inside the main catalogue repository. The download link is relative and works when hosted as a subfolder.

## Package notes

Automation Agent P8.0 with its Python source and the Windows executable that was present in the supplied archive.

The supplied EXE is included unchanged and could not be run in this Linux build environment. Configure your own OpenRouter key before starting. Do not run an executable unless you trust its origin.
