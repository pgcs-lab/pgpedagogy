# Our Apprenticeship Pedagogy

An interactive 3D version of the Primary Goal apprenticeship pedagogy, told as a rainforest rather than a farm.

Its basis is Tom Sherrington's *The Learning Rainforest*. Read it from the ground up: the rainforest floor, the roots, the trunk and branches, the canopy, and the emergent crown at the top.

**Live site:** https://pgcs-lab.github.io/pgpedagogy/

## The five layers

| # | Layer | What it shows | Strand |
|---|-------|---------------|--------|
| 1 | Roots | Eight beliefs about learning through apprenticeships | Establishing the conditions |
| 2 | Rainforest floor | Design backwards from the change (a trail you plan from the target end first), plus radical candour and a culture of kindness running through the ground | The workplace context |
| 3 | Trunk and branches | Put each KSB where it is learned best | Building the knowledge structure |
| 4 | Canopy | How learning develops (a five-stage cycle on a looping vine) | Exploring the possibilities |
| 5 | Emergent | The result: Knowledge, Skills, Behaviours, Identity, Impact | The outcome |

Our guiding commitment: evidence-informed, inclusive and continuously innovative practice.

## Using it

- **Drag** to look around, **scroll** or pinch to zoom.
- **Click anything that glows** to open that item.
- Use the **dots on the right** to jump between layers, or the arrow keys. `Esc` returns to the whole tree.
- Click the **macaw**. You'll see.

### Auto tour

Click **Play the tour** on the intro screen, or the play button in the bottom-right corner. The camera climbs through every layer and item on a loop (about four minutes a lap, with each stop timed to how much there is to read), with big on-screen captions and a progress bar along the bottom. Any click, drag, scroll or key press pauses it.

### Festive lights

From 20 November to 6 January the forest gets fairy lights through the canopy, a star on top and a hat for the macaw. The star button in the bottom-right corner switches them on or off at any time of year.

### Links straight to a layer

Add one of these to the end of the URL:

| Link ending | Opens |
|-------------|-------|
| `#roots` | Layer 1 |
| `#rainforest-floor` | Layer 2 (old `#forest-floor` links still work) |
| `#trunk-and-branches` | Layer 3 (old `#understorey` links still work) |
| `#canopy` | Layer 4 |
| `#emergent` | Layer 5 |
| `#tour` | Kiosk mode (see below) |

### Kiosk mode for events

Open the site with `#tour` on the end, for example `https://pgcs-lab.github.io/pgpedagogy/#tour`. It skips the intro and starts the auto tour. If someone stops to have a play, it picks the tour back up after 45 seconds of nobody touching it. Put the browser in full screen (`F11` on Windows) and leave it running.

## How it's built

It's one file: `index.html`. No build step, no dependencies to install, no framework.

- 3D: [Three.js](https://threejs.org/) 0.160, loaded from jsDelivr
- Font: Plus Jakarta Sans, from Google Fonts
- Everything else (the tree, the forest, the macaw, the fireflies) is generated in code when the page loads

It needs a browser with WebGL, which means any recent Chrome, Edge, Safari or Firefox, desktop or mobile. It also needs an internet connection the first time it loads, to fetch Three.js and the font.

## Editing the words

All of the text lives in one place near the top of the script in `index.html`: the `LEVELS` array. Each layer has a `title`, an `intro`, an optional `callout`, and a list of `items`, each with a title (`t`), an optional subheading (`q`) and a description (`d`).

Change the text, commit, and GitHub Pages will republish within a minute or two. Keep the number of items in each layer the same unless you also want to move things around in the 3D scene.

## Hosting

This repo is published with GitHub Pages from the `main` branch root. On a free GitHub account, Pages only works while the repo is **public**, so leave it that way. There's nothing sensitive in here, just the one HTML file.

To set it up on a fresh repo: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.

## Credits

Pedagogy: Primary Goal, built on Tom Sherrington's *The Learning Rainforest* ([teacherhead.com](https://teacherhead.com)). 3D version built with Claude.
