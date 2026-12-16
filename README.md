# Mistborn Reading Companion

![Mistborn · The Final Empire title panel with an engraved Luthadel emblem](assets/readme/mistborn-logo.svg)

An illustrated, spoiler-conscious guide to Brandon Sanderson’s first Mistborn novel. Keep your place as you read, look up a character you’ve met, and revisit finished chapters.

**[Open the Mistborn Reading Companion](https://b-amir.github.io/mistborn/)**

## Read along

- **Reading Desk** opens from the bottom of the page. Save your chapter, mark it in progress or finished, and add a scene note. Store separate page numbers or timestamps for ebook, audiobook, and GraphicAudio editions. Bookmarks and positions are saved in your browser.
- **Spoiler Shield** limits character entries, glossary definitions, and Allomantic metals to the part you’ve reached. Set it yourself or sync it to your bookmark.
- **Recap and character lookup** help you review your last two finished chapters or the current part, and find characters by name, nickname, role, or pronunciation.
### Character list

Browse 53 illustrated character dossiers by part and tap a row to expand it.

<img src="assets/readme/character-list.webp" width="382" alt="Mobile character list showing the first two entries in Part One, Vin and Reen">

### Character cards

Open a dossier to see the portrait, role, and cross-linked profile.

<img src="assets/readme/character-card.webp" width="382" alt="Expanded Kelsier dossier on mobile, showing his portrait, role, and linked summary">

### Glossary

Search 67 entries by term or category, and use the Allomancy reference to see which metals your progress has unlocked.

<img src="assets/readme/glossary.webp" width="382" alt="Mobile glossary with a search field, category tabs, and a two-column list of places">

## Install for offline reading

Open the [live companion](https://b-amir.github.io/mistborn/) while online. On iPhone or iPad, choose **Share → Add to Home Screen** in Safari. In Chrome on Android, open the browser menu and choose **Install app** or **Add to Home screen**. After the first online visit, the companion caches the guide for offline use.

## Run locally

Open [the standalone HTML file](output/Mistborn-Reading-Companion.html) in a browser, or serve the site locally to test installation and offline caching.

```sh
python3 -m http.server 8080 --directory output
```

Open [localhost:8080](http://localhost:8080/). The [GitHub Pages workflow](.github/workflows/deploy-pages.yml) publishes `output/` on pushes to `main`.

## Credits

An unofficial, non-commercial fan companion. Font licenses and reading sources are listed in [Credits](https://b-amir.github.io/mistborn/Mistborn-Reading-Companion.html#credits). Portrait attribution appears in the character entries.

The screenshots show Vin by Miranda Meeks and Kelsier by Deandra Scicluna. [Vin portrait source](https://coppermind.net/wiki/File:The_Ascendant_Warrior.jpg) · [Kelsier portrait source](https://coppermind.net/wiki/File:Kelsier_by_Deandra_Scicluna.jpg) · [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)
