![Balloon Explorers Club — Website](/images/title_text.png)

# Balloon Explorers Club

Archived website reconstruction based on the Wayback Machine capture from March 10, 2020.

**Click <a href="https://adevnameddell.github.io/balloonexplorersclub.com/" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

The aim is to retain the original presentation, content, imagery, navigation, and overall layout while keeping recovered assets available locally where possible.

## Project files

- `index.html` — Featured Member homepage.
- `interview.htm` — B.E.C. interview with Sir von Matterhorn.
- `images/` — Recovered original site graphics.
- `favicon.ico` — Recovered site favicon.
- `preservation/original-extraction/` — Preserved downloaded source files, capture variants, URL map, inventory, report, and missing-resource record.

## Or Run locally

Open `index.html` in a browser, or run a local server from this directory:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000/.

## Preservation notes

The original page structure, text, colours, typography, graphics, and fixed-width table layout have been retained. The homepage's interview link was corrected to point to the recovered local `interview.htm` page so it works offline. Downloader cache data, the downloader state file, and the redundant `_external` mirror were excluded from the packaged project. The original extraction files and capture metadata are retained under `preservation/original-extraction/`.

The extraction report records 54 missing resources. These include external links and assets that were not part of the selected archived capture; they have not been replaced with invented content. Links to external sites may require an internet connection.

## Rights and attribution

This is an unofficial archival and educational preservation project. The original site design credits Aaron Drake. All original names, writing, images, graphics, and other materials remain the property of their respective rights holders. This reconstruction is not affiliated with or endorsed by the original site creator or any referenced parties.
