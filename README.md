# SpiceMix

A daily word-ladder game with a culinary twist. Play at **[spicemix.app](https://spicemix.app)**.

## How to play

Turn the start word into the target word by changing **one letter per step**. Every step must be a real word. Press **Enter** to lock in each word.

```
BEET → MEET → MELT
```

- **Green border** means a valid move was locked in.
- **Red + shake** means an invalid word or more than one letter changed.
- **↩** reverts your last word (unlimited).
- **💡** gives a hint. Hints are re-solved from where you are, so they still work if you've wandered off the shortest path.

There are two puzzles a day: **Easy** (4 letters) and **Hard** (5 letters). Both reset at midnight.

### Streaks & badges

Streaks and badges are tracked separately for each difficulty:

| Streak | Badge |
| ------ | ----- |
| 3      | 🌿    |
| 7      | 🧄    |
| 14     | 🌶️    |
| 30     | 👨‍🍳    |
| 60     | 🏆    |

Progress is stored in `localStorage` in your browser. There are no accounts and no server.

## Project layout

The whole game (HTML, CSS, JS, word lists and puzzles) lives in one static file, `index.html`.

| File            | Purpose                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| `index.html`    | The game                                                                |
| `version.json`  | Current app version                                                     |
| `favicon.svg`   | Site icon                                                               |
| `CNAME`         | Custom domain for GitHub Pages (`spicemix.app`)                         |
| `gen.js`        | One-time puzzle generator (BFS shortest paths); outputs puzzle/word data |
| `fix_paths4.js` | Recomputes 4-letter puzzle paths against the game's dictionary and patches `index.html` |
| `fix_puzzles.js`| Seeded shuffle of the puzzle order                                      |
| `puzzles5.json`, `allwords5.txt` | 5-letter puzzle and dictionary data                    |

## Running locally

No build step is needed. Serve the folder and open it in a browser:

```sh
npx serve .
# or
python3 -m http.server
```

## Deployment

The site is served by GitHub Pages from `main`, using the custom domain in `CNAME`.

## Feedback

Use the **Share feedback** link in the in-game *How to Play* screen.
