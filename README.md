# Wiki Deployment Guide

This directory contains the markdown files for the GitHub wiki.

## Deploying to GitHub Wiki

GitHub wikis are separate git repositories. To deploy these files:

### One-Time Setup

1. Clone the wiki repository:
   ```bash
   git clone https://github.com/Indemnity83/home-assistant.wiki.git
   cd home-assistant.wiki
   ```

2. Copy all `.md` files from this directory to the wiki repository:
   ```bash
   cp ../wiki/*.md .
   ```

3. Commit and push:
   ```bash
   git add .
   git commit -m "Add blueprint documentation"
   git push
   ```

### Updating the Wiki

After making changes to files in `/wiki`:

1. Navigate to the wiki repository
2. Copy updated files
3. Commit and push

## Wiki Structure

- **Home.md** - Wiki homepage with navigation
- **Shutdown-Area.md** - Shutdown Area script blueprint docs
- **Secure-Area.md** - Secure Area script blueprint docs
- **Motion-Nightlight.md** - Motion Nightlight automation docs
- **Smart-HVAC-Control.md** - Smart HVAC Control automation docs
- **Whole-House-Fan-Controller.md** - Whole House Fan Controller docs

## Editing Wikis

You can edit the wiki either by:
1. **Git commits** (recommended for bulk changes)
2. **GitHub web UI** (quick edits)

The git approach keeps documentation version-controlled alongside code.
