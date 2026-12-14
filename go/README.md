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
| `notes`  | anything for you; the search, `/list` and `/info` show it |
| `drive`  | optional: the Google Drive copy (a file id, or a full `https://` link for a folder). Used by `/drive`. |
| `es`     | optional: the Spanish version, as another slug (or an `https://` link). Used by `/es`. Not needed when the Spanish slug is `<slug>-es` (or `...-es-pdf` for `...-pdf`). |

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

## Endings that work on every link

Add one of these to the end of any link, or to the start of a group of links:

| ending | what it does | example |
|---|---|---|
| `/list` | a page with every permanent link that starts with it, each with its title, notes and a Copy button, plus **Copy all links**. `go/list` lists everything. `.../videos/list` also lists the videos next to it. | `go/hawaii/list`, `go/hawaii/videos/list`, `go/list` |
| `/qr` | a printable QR code of the permanent link, with Print and PNG/SVG downloads. On a group (`go/hawaii/qr`, or `?sheet=1` from a list) it makes a sheet of QR codes, one per link. | `go/hawaii/video-pele/qr`, `go/hawaii/qr` |
| `/info` | what the link opens now, its type, status and notes, when it was added and last changed, and its other versions. It does not redirect. | `go/hawaii/video-pele/info` |
| `/drive` | the Google Drive copy (from the `drive` column), for when YouTube is blocked. Slides, Docs and Drive links simply open as usual. Add `?embed=1` for Drive's player. | `go/hawaii/video-pele/drive` |
| `/es` | the Spanish version when there is one, otherwise the usual (English) link. | `go/f26/m6/sw/es` |

A QR code always holds the permanent link, so printed codes keep working after a re-upload.
"Last changed" on `/info` comes from `go/links-meta.json`, which the GitHub Action rebuilds from the history of `links.csv` (about a minute after a change).
Because of these endings, a slug cannot end in `/list`, `/qr`, `/info`, `/drive` or `/es` (the check script says so).

## Extras for videos

- `?t=1:35` (or `?t=95`) starts a YouTube video at 1:35. Example: `/go/f26/m6/video-merge-spell?t=1:35`
- `?embed=1` gives the embeddable player, for an iframe in Canvas or PreTeXt:
  `<iframe src="https://mathceo-uci.github.io/go/f26/m6/video-merge-spell?embed=1" title="Merge Spell video" ...>`
  This works for YouTube videos and playlists, Google Slides, and Google Drive files such as an mp4 in a Media folder
  (Drive's `/preview` player), e.g. `https://mathceo-uci.github.io/go/hawaii/video-pele?embed=1`.

Google Slides "Insert video" needs a real YouTube address, not a `/go/` link. After a re-upload, those embeds still need to be swapped by hand.
