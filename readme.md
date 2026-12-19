# SVG Dark/Light Mode Test

Testing automatic `prefers-color-scheme` detection inside an SVG on GitHub.

## Preview

### Standard Markdown Image
![Windows + Rust Logo](./logo.svg)

### HTML `<img>` Tag (Resized)
<img src="./logo.svg" alt="Windows + Rust Logo" width="200" height="200" />

## How to Test on GitHub
1. Save the updated SVG code as **`logo.svg`** in the root of your repository alongside this **`README.md`**.
2. Open your GitHub **Settings -> Appearance** (or toggle your OS/browser dark mode if GitHub is set to *Sync with system*).
3. Refresh the repository page to confirm the background and Rust emblem invert while the Windows squares stay `#0078D4`.

> **Note:** GitHub sanitizes raw inline `<svg>` tags in Markdown for security, so referencing the file via `![]()` or `<img src="...">` is required for the embedded `<style>` media query to execute.
