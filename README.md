<p align="center"><img src="screenshots/icon.png" width="96" alt="Linkwise app icon"></p>
<h1 align="center">Linkwise</h1>
<p align="center"><b>A notebook where ideas connect.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Linkwise screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Linkwise screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Linkwise screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Linkwise screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Linkwise screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Linkwise screen 6"></p>

## About

Linkwise is a notebook that grows into a web of ideas. Write in Markdown, link notes with [[double brackets]], and Linkwise suggests notes as you type. Links to notes that don’t exist yet are shown dashed, so you can tap one to create it.

Every note shows its backlinks and the places it’s mentioned without a link, so connections surface on their own. Tag notes with #hashtags, start each day with a daily note, tick tasks right in the preview, and search everything instantly. The Graph tab draws your notes as a living network you can drag and explore, and Export copies your whole notebook as Markdown.

The home screen shows a 3D network of your notes, slowly turning.

## Features

- Markdown notes with live preview
- [[Wiki links]] with autocomplete
- Backlinks and unlinked mentions
- Tags, tasks and daily notes
- Instant full-text search
- Interactive note graph
- Export everything as Markdown
- Live 3D knowledge graph

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/linkwise/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/linkwise.git
cd linkwise
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.linkwise` |
| Category keywords | notes, zettelkasten, second brain, wiki, markdown, knowledge graph |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
