# PandoPie: article outline for HackerNoon

> **Draft outline for review.** Not the article yet. Screenshots are placeholders; put the pictures in an `images/` folder and change the paths.

## Title ideas

- PandoPie: A Pie Menu for the Web in One HTML File
- Tap It, Flick It: Bringing Pie Menus Back to the Web
- Why I Built a Pie Menu, and Why Your Hand Learns It Faster Than a List
- One File, No Build Step: A Touch-First Pie Menu for Any Web App

**Subtitle idea:** An open-source radial menu that works with touch, mouse, pen and keyboard, and that you (or your AI agent) can copy from a single file.

## 1. The hook

Open with the feeling: on a phone, the menu you want is always at the far end of the screen or three taps deep. A pie menu opens under your finger, and every choice is the same short flick away.

![Screenshot: the demo's home screen with the leaf in the middle](images/home.png)

## 2. Why pie menus

- Every slice is the same distance from where you pressed, so your hand learns the directions.
- After a few uses you stop reading: up is Contacts, a letter or a flick does the rest.
- Pie menus have a long history on desktops and in games; they're rare on the web. (Rob: add your own history or references here.)

## 3. Meet PandoPie

- Tap anywhere and the pie opens where you tapped. Tap a slice, or hold and flick without lifting.
- A slice can open an inner ring, and that ring another, in one stroke.
- Touch, mouse, pen and keyboard, in any modern browser.

![Screenshot: the first ring open, one slice highlighted](images/pie-open.png)

![Screenshot or GIF: a flick through Appearance into Accent, two rings deep](images/inner-ring.gif)

## 4. A tour of the demo

The live demo is a small address book run from one pie: https://rob-mccormack.github.io/pando-pie-hackernoon/

- Where things are: Contacts at the top, then New, Search, Appearance, Help and About, clockwise.
- The middle of the first ring opens a list of every command, which you can search by typing.
- Windows grow out of the slice you picked and shrink back into the leaf.
- Delete asks first with a small pie: Delete on the right, Cancel on the left and in the middle.
- Contacts stay in the browser (IndexedDB). Nothing is sent anywhere.

![Screenshot: the command list opened from the middle](images/command-list.png)

![Screenshot: the small confirm pie over a contact](images/confirm-delete.png)

## 5. Keyboard too

Space or Ctrl+K opens the pie, a second Ctrl+K opens the command list, a letter runs the matching slice, arrows pick a direction, Enter chooses, Esc closes. A short table works well here.

## 6. One file, no build step

- The pie, its styles, the icons and the example app live in one HTML file.
- The file is split into marked sections: `PandoPie: copy as-is` and `Your app: replace this`.
- The pie has no dependencies. The example app uses BeerCSS from a CDN for its look.

![Screenshot: the top of the file, with the section markers](images/file-sections.png)

## 7. The menu is data

Show the short code sample: write each command once, then say where it sits in the pie. Mention `app.run(id, args)` as the one door for buttons, keys, scripts, tests and AI agents.

## 8. Built to be edited by an AI agent

The file opens with notes written for AI agents: what PandoPie is, how to plug in commands, which rules to keep and which parts to copy. Point an agent at the file and ask it to turn the address book into your app. (Rob: add your own experience of building it this way.)

## 9. Try it and take it

- Live demo link.
- Repo link: https://github.com/Rob-McCormack/pando-pie-hackernoon
- MIT licence, icons from Lucide (ISC).
- Close with an invitation: what would you put in a pie?

## Notes for Rob

- HackerNoon likes a cover image and short sections; the leaf could anchor the cover.
- A GIF of a flick will do more than any paragraph; section 3 is the place for it.
- Check the demo link works once GitHub Pages is on.
