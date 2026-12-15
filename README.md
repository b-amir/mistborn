# Mistborn — The Final Empire · Reading Companion

An illustrated, spoiler-conscious reading companion and offline-capable Progressive Web App (PWA) for Brandon Sanderson's *Mistborn: The Final Empire*.

## Features

- **Reading Desk:** Track your current chapter, reading point (*In progress* / *Finished*), optional scene notes, and saved positions across **Ebook**, **Audiobook**, and **GraphicAudio** editions — persisted in `localStorage`.
- **Spoiler Shield:** Seal characters, glossary entries, and Allomantic metals past your current Part (`Prologue` through `Part Five`), with optional automatic sync from your Reading Desk bookmark.
- **30-Second Recap & Who Was That?:** Refresh your memory on the last two finished chapters (or the current Part) and look up characters by name, nickname, role, or phonetic pronunciation without spoiling ahead.
- **53 Illustrated Character Dossiers & 67-Entry Glossary:** Cross-linked entries with embedded portraits and embedded *Cormorant Garamond* / *Spectral* fonts so the companion works completely offline.
- **Allomancy at a Glance:** Quick field reference of Allomantic metals unlocked alongside your progress.

## Repository Layout

```text
.
├── .github/workflows/
│   └── deploy-pages.yml              # GitHub Actions workflow publishing ./output to GitHub Pages
├── assets/
│   ├── icons/                        # Source SVGs (icon, maskable, favicon) and rendered PNGs
│   └── portraits/                    # 53 individual character portrait JPEGs (640×800)
├── output/                           # Deployable static site & PWA root
│   ├── .nojekyll
│   ├── index.html                    # Root redirect to Mistborn-Reading-Companion.html
│   ├── manifest.webmanifest          # PWA Web App Manifest
│   ├── sw.js                         # Cache-first Service Worker for offline mobile launch
│   ├── Mistborn-Reading-Companion.html
│   └── icons/                        # PNG & SVG icons referenced by the manifest and HTML
├── .gitignore
└── README.md
```

## Local Usage

- **Standalone file:** Open `output/Mistborn-Reading-Companion.html` directly in any desktop browser (the inline SVG favicon, embedded fonts, and all 53 portraits work offline).
- **Local PWA testing:** Serve `output/` over `http://localhost` so the browser registers the Web App Manifest and Service Worker:

  ```sh
  python3 -m http.server 8080 --directory output
  ```

  Then open `http://localhost:8080/`.

## Deploying Free on GitHub Pages

1. Create a new repository on GitHub (public repositories include GitHub Pages for free).
2. Add the remote and push `main`:

   ```sh
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

3. On GitHub, go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
4. Wait for the **Deploy to GitHub Pages** workflow to finish, then open your live `https://<your-username>.github.io/<your-repo>/` URL.

## Installing on Your Phone

Once hosted over HTTPS (for example on GitHub Pages):

- **iPhone / iPad (Safari):** Open the GitHub Pages URL → tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** Open the GitHub Pages URL → tap the **Install app** banner or **⋮ → Install app**.

After the first visit, `sw.js` caches the companion and icons locally so it launches full-screen and works offline.

## Credits & Disclaimer

An unofficial, non-commercial fan-made reading companion. Not affiliated with Brandon Sanderson, Dragonsteel, or the publishers. Published character illustrations are reproduced from [The Coppermind](https://coppermind.net) under CC BY-NC-ND 4.0 and credited individually inside the companion; interpretive portraits and monogram plates were generated for this guide.
