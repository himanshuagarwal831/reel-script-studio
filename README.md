# Reel Script Studio
### @allthingscreditcard

A personal AI-powered Instagram Reel script generator for credit card and miles content.

## Features
- One-time onboarding: paste sample scripts to train the AI on your writing style
- Manual mode: fill in topic, angle, data points, and generate a script
- From URL mode: paste an Instagram, Reddit, or X/Twitter link and generate a script from it
- Script library: save and browse all generated scripts
- Persistent storage via localStorage

## Setup
This is a single-file app. No build step, no dependencies.

### To run locally
Just open `index.html` in any browser.

### To deploy on GitHub Pages
1. Upload both files to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → main → / (root)**
4. Save — your site will be live at `https://yourusername.github.io/repositoryname`

## API Key
This app calls the Anthropic API directly from the browser.  
**For personal use only** — do not share the URL publicly as it exposes API usage to anyone with the link.

## Tech
- Vanilla HTML / CSS / JS — no framework
- Anthropic Claude API (`claude-sonnet-4-20250514`)
- Web Search tool for URL-based generation
- localStorage for persistent script library and profile
