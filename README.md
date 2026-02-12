# FAQ Management Plugin

Core plugin files for the **FAQ Management Plugin** for Brilliant Directories. This repository contains only the essential widget files used for installation and deployment.

## Contents

| Path | Description |
|------|-------------|
| `admin/FAQ Management Plugin.php` | Admin widget – FAQ management interface (groups, questions, design, page assignment, priority). |
| `admin/FAQ Management Plugin.css` | Styles for the admin widget (loader, tabs, forms, layout). |
| `frontend/FAQ Global Renderer.php` | Frontend widget – renders FAQs on pages (page detection, assignments, JSON-LD, accordion output). |

## Requirements

- **Brilliant Directories** (BD) – widgets are installed as BD data widgets.
- PHP and MySQL as provided by your BD environment.

## Use with the Tool Installer

These files are the ones used by the **Tool Installer** (license-based installer) to deploy the FAQ plugin to a BD site via the BD API:

1. Build step copies these files into `plugin-assets` (as `admin.php`, `admin.css`, `global-renderer.php`).
2. Install step sends them to BD as widgets: **FAQ Management Plugin** (admin) and **FAQ Global Renderer** (frontend).

For full installation flow, database schema, and CDN setup, use the main FAQ Tool project or the Tool Installer documentation.

## Publish to GitHub

1. On GitHub, click **New repository**. Name it e.g. `FAQ-Management-Plugin`.
2. Do **not** initialize with a README (this folder already has one).
3. In your terminal, from this folder run:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: FAQ Management Plugin core files"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/FAQ-Management-Plugin.git
   git push -u origin main
   ```
   Replace `YOUR_USERNAME` with your GitHub username.

## License

See the main project or your distribution terms.
