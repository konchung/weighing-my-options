# Weighing My Options

A kanban-style board for making decisions. Each option gets its own column of pros and cons, and each point is weighted from 1 to 5. The board adds them up and ranks the options, so you can see which choice comes out ahead and why.

It's a single HTML file with no build step, no dependencies, no account and no server.

## Features

- **Multiple boards as tabs**, one per decision
- **One column per option**, with separate Pros and Cons lanes
- **Weights from 1 to 5** on every point; tap the bars on a card to change its weight
- **Live ranking**: each option's net score (pros minus cons), with bars comparing pros and cons
- **Drag and drop** cards between options, or between pros and cons (on phones, use the card's edit dialog)
- **Sort by score**, **undo** (button or Ctrl/Cmd+Z), and **copy summary** as plain text
- **Export and import** boards as JSON, to back them up or move them between devices (an import opens as a new tab)
- **About** page with the version, developer and links (also at `#about`)
- Light and dark themes, follows your system setting
- Works on desktop and mobile

## Usage

Open `index.html` in a browser, or host it anywhere that serves static files (GitHub Pages works).

- Each board is a tab. **+ New board** adds one; click a tab to switch (or use the left and right arrow keys).
- Click the title to rename or delete the board. Deleting your only board resets it to a blank "Untitled board".
- **+ Add option** adds a column; click an option's name to rename or delete it.
- **+ Add pro / + Add con** adds a point; click a point's text to edit it, change its type or weight, move it to another option, or delete it.
- **Export** saves the current board; **Import** adds a saved board as a new tab.

### Scoring

```
net score = (sum of pro weights) − (sum of con weights)
```

Use 1 for a minor point and 5 for a deal-maker or deal-breaker.

## Data and privacy

Your boards are saved in your browser's `localStorage` on your device. Nothing is sent anywhere. Clearing your browser data deletes them, so use **Export** to keep copies.

Each board exports as plain JSON:

```json
{
  "v": 1,
  "title": "Which laptop should I buy?",
  "sort": false,
  "options": [
    {
      "id": "a",
      "name": "Lightweight ultrabook",
      "cards": [
        { "id": "a1", "kind": "pro", "w": 5, "text": "Easy to carry every day" },
        { "id": "a3", "kind": "con", "w": 3, "text": "Few ports; needs a dongle" }
      ]
    }
  ]
}
```

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.

The app is then served at `https://<your-username>.github.io/<repository-name>/`.

## License

[MIT](LICENSE)
