# Crossdock

A free crossword tile game to play with friends in turns, right in a phone browser. No app, no account, no ads. It is an original game with its own name, look and board pattern.

**Play:** https://markfourman.github.io/crossdock/

## What it does

- **Rooms:** start a room, share the 5-letter code, and the game starts when your friend joins
- Two to four players online, live or hours apart
- Pass and play on one phone, or play the computer (Easy, Medium, Hard, Expert)
- Regular tile values and counts, bonus squares, and 50 points for using all seven tiles
- 171,852-word dictionary built in, with a search screen and short meanings
- Tap a tile or an underlined word to see what it means
- Illustrated rules, a first-turn guide and a **Bigger text** option
- Timers: none, per turn, or a chess clock
- Words are checked automatically, or turn on bluffing with challenges
- Installs to the home screen and opens without internet
- Hints, tile tracker, move review, chat, rematch, stats, light and dark themes

## Put it online with GitHub Pages

1. On GitHub, create a new public repository named `crossdock`.
2. Unzip `crossdock.zip`. Choose **Add file > Upload files**, add everything that was inside it, then choose **Commit changes**.
3. Open **Settings > Pages**. Under **Branch**, pick `main` and `/ (root)`, then **Save**.
4. Wait a minute or two, then open https://markfourman.github.io/crossdock/

To update the game later, upload the new files the same way. Games in progress stay saved on each phone.

## Files

- `index.html`: the whole game, including the dictionary
- `config.js`: your tip link and contact link
- `manifest.webmanifest`, `sw.js` and the icons: let phones install the game and open it offline
- `privacy.html`: the privacy page that app stores ask for
- `share.png`, `screen-1.png`, `screen-2.png`: pictures for link previews and the install prompt

## Turn on the coffee button

Open `config.js` on GitHub, tap the pencil, and put your tip page between the quotes after `coffee:`. For example:

```js
coffee: "https://ko-fi.com/yourname",
```

The button then appears on the home screen and after each game. It stays hidden while the link is empty, and in app store versions (addresses with `?app=play` or `?app=ios`), because the stores have their own rules for tips.

## Play in 3 steps

1. You tap **Start a room** and send your friend the link or the 5-letter code.
2. Your friend opens the same page, taps **Join a room**, types the code and their name.
3. The game starts. Take turns right away or hours apart.

To test both seats on one device, add `?p=2` to the address in a second tab.

## How online play works

There is no server of your own. Both phones keep the full list of moves and rebuild the same board from it. Moves travel through [ntfy.sh](https://ntfy.sh), a free public message relay. They are encrypted with a key made from the room code. A short code is easy to type but is not strong security, so keep private things out of the chat. If the relay is down, the game offers to send the turn as a text message instead.

Good to know:

- ntfy.sh limits each visitor to 250 messages a day. A move uses two.
- The relay holds a move for about 3 days. After that, open the game on both phones around the same time, or use **Menu > Text them it's their turn**.
- Games are saved in each phone's browser. Clearing browser data removes them.
- Online play trusts both players. Someone determined could dig their opponent's tiles out of the page.
- You can run your own ntfy server and enter its address in **Settings > Advanced** on every phone.

## Change the board

Search `index.html` for `const LAYOUT`. It is a 15 by 15 picture of the bonus squares that you can edit. Everyone in a game needs the same version of the file.

## More of my projects

- [Design Modularity Slider](https://markfourman.github.io/design-modularity-slider/)
- [Cargo Voyage](https://markfourman.github.io/cargo-voyage/)
- [Canada's Free Trade Map](https://markfourman.github.io/canada-fta-map/)

## Credits

- Word list: ENABLE (public domain), extended with SCOWL. SCOWL is copyright 2000-2016 by Kevin Atkinson; its full notice is inside `index.html`.
- Word meanings: WordNet 3.1, copyright 2011 by Princeton University (licence text inside `index.html`), plus short meanings written for this game.
- Font: Barlow by Jeremy Tribby, SIL Open Font License 1.1.
- Built by Mark Fourmanovskis with Claude.

Crossdock is an independent project. It is not connected to Hasbro, Mattel or the SCRABBLE brand.
