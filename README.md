# Framer CMS Archive

A static copy of a Framer CMS site, the last batch of a one-person generative content pipeline. It was saved as HTML in March 2025 and is live at [ai-generated-content.august.style](https://ai-generated-content.august.style/).

## What It Was

  - One Framer CMS site published three kinds of generated content: the A.S.Daily briefing articles, a fashion lookbook, and the art print shop.
  - One reusable Framer component read a Notion database to fill all three.
  - The briefings went with A.S.Daily Polytechnic Briefings, an AI-researched science podcast.

## What's Here

  + 499 HTML pages
    - `index.html` and `briefings.html`: the briefings list
    - `briefings/polytechnic/`: 50 briefing articles
    - `lookbook.html`: the Messenger, the first of the Autumn lookbook's nine archetypes
    - `shop.html` and `shop/arthistorymuseum/`: 445 print pages
  - No local assets. Every image, font, and the Framer runtime still load from Framer's CDN, `framerusercontent.com`. The pages render only while Framer keeps serving those files.

## The Rescue

This export needed no repair scripts. Three Webflow exports from the same pipeline did. Across the three, 55 Python scripts brought back 1,326 pages:

| Site                                 | Repo            | Scripts | Pages |
| ------------------------------------ | --------------- | ------- | ----- |
| 2023 portfolio                       | `webflow-2023`  | 16      | 75    |
| ArtMovementMuseum store and lookbook | `webflow-store` | 11      | 1,109 |
| Astrofluenced                        | `astrofluenced` | 28      | 142   |

## Run It Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html`. It needs a network connection, since every asset loads from Framer's CDN. Locally, open pages by their `.html` names. GitHub Pages also serves them without the extension.

## Status

Archived. This copy keeps the site's last published state.
