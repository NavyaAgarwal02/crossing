# Crossing: every rep moves you forward

A mobile web app where friends build one bridge together. Every rep lays a plank. Missing a day never removes anything.

## Run it
Open `index.html` in a browser. There is no build step, login, server or API key.

## Publish it (GitHub Pages)
1. Create a public repository and upload these files.
2. Settings > Pages > Deploy from a branch > `main` > `/ (root)`.
3. Open the link in a private window to check it.

## How it works
- One file: `index.html` (HTML, CSS, plain JavaScript).
- Progress is stored in the browser (`localStorage`).
- Friends connect through links. The part after `#` holds a random ID, a nickname and a plank total.
- 1 rep = 1 plank. 3 seconds of a timed move = 1 plank. A crossing is 150 planks.
- Two or more days away: a short session with gold planks.
- "Too easy / Just right / Too hard" scales the next session. This is a simple rule, not AI.

## Limits
- Reps are self-counted.
- A friend's total updates when you open a new link from them; there is no live sync.
- Each person sees the friends whose links they have opened.
- Data is lost if browser storage is cleared.
- "Demo: skip 3 days" in the You tab exists to show the comeback screen.

## Credits
Manrope font (SIL Open Font License), loaded from Google Fonts. Built with AI assistance (see AI notes).
