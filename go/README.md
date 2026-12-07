# Permanent links (`/go/`)

Every row in `links.csv` is a link that never changes:

```
https://mathceo-uci.github.io/go/<slug>
```

Put that link in PreTeXt, slides, Canvas or anywhere else. When a video or file is replaced, change the `url` in `links.csv`. Every place that uses the link then opens the new version.

All links, with search: https://mathceo-uci.github.io/go/

## Change a link (for example, after a YouTube re-upload)

1. On github.com, open `go/links.csv` and click the pencil (Edit).
2. Find the row and replace the `url` with the new one. Keep the `slug` exactly the same.
3. Click **Commit changes**. The link opens the new URL as soon as GitHub Pages has updated (about 1 minute).

## Add a link

Add a row at the end. The columns are:

| column | what goes there |
|---|---|
| `slug` | the permanent name: lowercase, numbers, `-` and `/` only. Never change it once used. |
| `url`  | where it should go right now (must start with `https://`) |
| `type` | `video`, `playlist`, `slides`, `pdf`, `doc`, `sheet`, `canvas`, `image`, `audio`, `web`, `folder` or `form` |
| `title`| what it is. Pages and screen readers show this title. |
| `status` | empty, or `CANCELLED` to retire a link (people then see "This link was retired") |
| `notes`  | anything for you; only the search uses it |

A new link works right away (`404.html` handles it). A GitHub Action then gives it its own folder, `go/<slug>/`, and checks the file for typos. If the Action fails, its log names the line with the problem.

## Naming pattern

`<quarter>/<meeting>/<item>`, for example:

| slug | what |
|---|---|
| `f26/m6/tg`, `f26/m6/tg-pdf` | Teaching Guide (slides viewer / PDF) |
| `f26/m6/sw`, `f26/m6/sw-pdf`, `f26/m6/sw-es`, `f26/m6/sw-es-pdf` | Student Workbook, English and Spanish |
| `f26/m6/la` | LA slides |
| `f26/m6/videos` | the meeting's YouTube playlist |
| `f26/m6/video-<name>` | one video, e.g. `f26/m6/video-merge-spell` |
| `f26/m6/prep-hw`, `f26/m6/ref-hw` | Canvas homework |
| `f26/c6/coaching` | coaching slides |
| `img/<name>` | images (or put the image file itself in the repo: its address never changes) |

## Extras for videos

- `?t=1:35` (or `?t=95`) starts a YouTube video at 1:35. Example: `/go/f26/m6/video-merge-spell?t=1:35`
- `?embed=1` gives the embeddable player, for an iframe in Canvas or PreTeXt:
  `<iframe src="https://mathceo-uci.github.io/go/f26/m6/video-merge-spell?embed=1" title="Merge Spell video" ...>`
  This works for YouTube videos and playlists, Google Slides, and Google Drive files such as an mp4 in a Media folder
  (Drive's `/preview` player), e.g. `https://mathceo-uci.github.io/go/hawaii/video-pele?embed=1`.

Google Slides "Insert video" needs a real YouTube address, not a `/go/` link. After a re-upload, those embeds still need to be swapped by hand.
