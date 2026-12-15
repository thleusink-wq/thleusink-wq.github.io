# Portfolio website: project notes

Tyler's personal portfolio site, live at https://thleusink-wq.github.io (GitHub Pages, repo thleusink-wq/thleusink-wq.github.io).

* The whole site is one self-contained file, `index.html`: styles, script and both project screenshots (embedded as base64 JPEGs) are all inside it.
* To update: edit `index.html`, then commit and push to `main`. The live site updates in a minute or two.

## Design (keep as is)

* Red and black: black page and hero, red (`#d7192b` / `#ff3b47`) accents, red buttons, solid red contact band. Fonts: Syne for headings, Inter for body.
* Hero picture: an inline SVG of a trading dashboard (red and white candlestick chart, code panel, stats ring) floating over a glowing red perspective grid. Tyler likes it exactly as it is: don't add more detail and don't add a red background.
* Top-left logo reads "TL". Headline: "I'm Tyler. I trade futures and build my own tools." (He may change it later.)

## Content rules

* Tone: professional, short and honest. Never claim anything Tyler hasn't done or a tool can't do.
* Say openly that he builds with AI tools like Claude Code.
* Projects (only real ones, each with a real screenshot):
  * Stock Watch: Python tool that scans about 190 stocks a day, scores them on momentum, dips, volume and upside, pulls the news behind the top picks and writes a plain-English daily brief. Uses his Robinhood scans.
  * Jarvis: Python voice assistant built with Claude Code. Whisper speech recognition runs on his PC and listens for the wake word; Claude Haiku (via API) does the reasoning. It answers questions, searches his files and the web, and opens apps. It is NOT fully local, so keep that wording accurate. Music control isn't set up yet, so don't list it.
* About section: DMACC A.A.S. Business Administration & Entrepreneurship, 2026 to 2028; Domino's delivery driver since Dec 2025; door-to-door sales in Nashville, summer 2025; futures day trading (MNQ); GED Nov 2024.
* Deliberately left off: phone number, the window-cleaning job, the pizza-shop class project, where he got his GED.
* Contact: thleusink@outlook.com only. Heading "Get in touch"; open to entry-level roles, internships and project work in business, trading or tech.

## Ideas for later

* Add a LinkedIn link once he has a profile.
* Add new projects as he builds them, each with a real screenshot (no account numbers or personal details showing).
