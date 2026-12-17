# A Menu for Your Thumb and AI

*An open-source circular menu for web apps. Tap anywhere and flick with your thumb, or let an AI agent call the same commands in code.*

> **Draft outline for review.** Not the article yet. Screenshots are placeholders; put the pictures in an `images/` folder and change the paths.

## 1. The hook

Open with the feeling: on a phone, the menu you want is always at the far end of the screen or three taps deep. A pie menu opens under your finger, and every choice is the same short flick away.

![Screenshot: the demo's home screen with the leaf in the middle](images/home.png)

## 2. Why pie menus

- Every slice is the same distance from where you pressed, so your hand learns the directions.
- After a few uses you stop reading: up is Contacts, a letter or a flick does the rest.
- Pie menus have a long history on desktops and in games; they're rare on the web. (Rob: add your own history or references here.)

## 3. How much faster? A back-of-the-envelope estimate

These are estimates from a standard model of pointing, not measurements of PandoPie. Fitts's law says the time to hit a target grows with how far away it is and shrinks with how big it is:

`time = a + b × log2(distance / width + 1)`, with textbook values of a ≈ 0.1 s and b ≈ 0.15 s per bit.

Picture a 390 × 844 point iPhone held in one hand, the thumb resting in the lower middle of the screen:

| Where the menu is | Thumb travel | Target size | Time per pick |
|---|---|---|---|
| Bottom toolbar, 5 buttons | about 190 pt | 49 pt | about 0.45 s |
| Top bar or menu button | about 590 pt | 44 pt | about 0.7 s, often plus a change of grip |
| PandoPie, 6 slices | about 80 pt, one short flick | about 84 pt, with no outer edge to miss | about 0.25 s |

Two levels deep, the gap grows: "More" on a toolbar and then an item on the sheet that slides up takes about 0.95 s, while two flicks through PandoPie take about 0.5 s.

By this model, each pick is about 45% faster with 60% less thumb travel than a bottom toolbar, and about 65% faster with 85% less travel than a menu at the top. Treat those as the upper end of what to expect. In a 1988 study, Callahan and colleagues found pie menus about 15% faster than ordinary lists, with fewer errors.

## 4. Meet PandoPie

- Tap anywhere and the pie opens where you tapped. Tap a slice, or hold and flick without lifting.
- A slice can open an inner ring, and that ring another, in one stroke.
- Touch, mouse, pen and keyboard, in any modern browser.

![Screenshot: the first ring open, one slice highlighted](images/pie-open.png)

![Screenshot or GIF: a flick through Appearance into Accent, two rings deep](images/inner-ring.gif)

## 5. A tour of the demo

The live demo is a small address book run from one pie: https://rob-mccormack.github.io/pando-pie-hackernoon/

- Where things are: Contacts at the top, then New, Search, Appearance, Help, About and Reset samples, clockwise.
- The middle of the first ring opens a list of every command, which you can search by typing.
- Windows grow out of the slice you picked and shrink back into the leaf.
- Delete asks first with a small pie: Delete on the right, Cancel on the left and in the middle.
- Contacts stay in the browser (IndexedDB). Nothing is sent anywhere.

![Screenshot: the command list opened from the middle](images/command-list.png)

![Screenshot: the small confirm pie over a contact](images/confirm-delete.png)

## 6. Keyboard too

Space or Ctrl+K opens the pie, a second Ctrl+K opens the command list, a letter runs the matching slice, arrows pick a direction, Enter chooses, Esc closes. A short table works well here.

## 7. One file, no build step

- The pie, its styles, the icons and the example app live in one HTML file.
- The file is split into marked sections: `PandoPie: copy as-is` and `Your app: replace this`.
- The pie has no dependencies. The example app uses BeerCSS from a CDN for its look.

![Screenshot: the top of the file, with the section markers](images/file-sections.png)

## 8. The menu is data

Show the short code sample: write each command once, then say where it sits in the pie. Mention `app.run(id, args)` as the one door for buttons, keys, scripts, tests and AI agents.

## 9. Built to be edited by an AI agent

The file opens with notes written for AI agents: what PandoPie is, how to plug in commands, which rules to keep and which parts to copy. Point an agent at the file and ask it to turn the address book into your app. (Rob: add your own experience of building it this way.)

## 10. Try it and take it

- Live demo link.
- Repo link: https://github.com/Rob-McCormack/pando-pie-hackernoon
- MIT licence, icons from Lucide (ISC).
- Close with an invitation: what would you put in a pie?

## Notes for Rob

- HackerNoon likes a cover image and short sections; the leaf could anchor the cover.
- A GIF of a flick will do more than any paragraph; section 4 is the place for it.
- Check the demo link works once GitHub Pages is on.
- Check the Callahan et al. 1988 pie menu study in section 3 before publishing: the figures (about 15% faster, fewer errors) were quoted from memory, so confirm them and add a link.
- Section 3's numbers are model estimates. If you can, time a few real picks on a phone and swap in your own figures.
