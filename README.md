<p align="center">
  <img src="pandopie-leaf.png" alt="PandoPie leaf" width="120">
</p>

<h1 align="center">PandoPie</h1>

<p align="center"><strong>A round pie menu for the web, in one HTML file.</strong></p>

<p align="center">
  <a href="https://rob-mccormack.github.io/pando-pie-hackernoon/">Live demo</a> ·
  <a href="pandopie-hackernoon.md">Article outline</a> ·
  <a href="LICENSE">MIT licence</a>
</p>

> **Draft:** this README is a first draft for review.

This repository goes with my HackerNoon article about PandoPie. It holds the demo page and the article, and nothing else.

## What PandoPie is

Tap anywhere and a pie menu opens where you tapped. Tap a slice, or hold and flick toward it without lifting. A slice can open an inner ring, so a choice two or three levels deep is one smooth stroke.

Every slice is the same short distance from your finger, so your hand learns the directions. After a few uses you stop reading the menu.

It works with touch, mouse, pen and keyboard, in any modern browser, on phones as well as computers.

## The demo

The [live demo](https://rob-mccormack.github.io/pando-pie-hackernoon/) is a small address book run from one pie. Its Help and About screens explain the rest.

- **Where things are:** up is Contacts. Clockwise from there: New, Search, Appearance, Help and About.
- **The middle:** on the first ring it opens a list of every command. On an inner ring it goes back.
- **Keys:** Space or Ctrl+K (⌘K on a Mac) opens the pie. A letter runs the slice that starts with it. Arrows pick a direction and Enter chooses.
- **Your data:** the contacts are kept in your browser only, in IndexedDB. Nothing is sent anywhere.

## Compared with a conventional menu

The [same address book with a conventional menu](https://rob-mccormack.github.io/pando-pie-hackernoon/conventional.html) has the pie taken out and the usual BeerCSS layout put in: a top bar, a bottom bar with Contacts, Search and Settings, and a round + button for New. Everything else is the same, so only the menu differs.

The [side-by-side page](https://rob-mccormack.github.io/pando-pie-hackernoon/compare.html) shows both in two phone frames. Pick a task, press Start for one side and do it there; it counts your taps and times you, and keeps a table of your runs.

## Use the template

[`docs/index.html`](docs/index.html) is the whole thing: the pie, its styles, the icons and the example app in one file. There is no build step.

1. Download `docs/index.html` and open it in a browser.
2. Read the notes at the top of the file. They explain the parts, for a person or an AI agent.
3. Keep the blocks marked `PandoPie: copy as-is`. Replace the blocks marked `Your app: replace this` with your own app.

The pie itself has no dependencies. The example address book is styled with [BeerCSS](https://www.beercss.com/), which loads from jsDelivr, so the demo needs an internet connection for its styles.

## What's here

```
docs/index.html         the demo and template, served by GitHub Pages
docs/conventional.html  the same app with a conventional menu
docs/compare.html       both side by side, with a tap counter
pandopie-hackernoon.md  the HackerNoon article
pandopie-leaf.png       the PandoPie leaf
licences/               licences for bundled third-party parts
LICENSE                 MIT
```

## Licence

PandoPie is released under the [MIT licence](LICENSE). The icons are from [Lucide](https://lucide.dev), under the ISC licence ([`licences/LUCIDE-LICENSE.md`](licences/LUCIDE-LICENSE.md)).
