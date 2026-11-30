# Md Nurul Kadir — Portfolio website

The website at **https://mnkadir.github.io**. It is a plain static site hosted by GitHub Pages: no build tools, nothing to install.

## How to update the website (no coding)

### Add a conference, seminar, certificate, interview, award or news item

1. Open the form: **https://github.com/mnkadir/mnkadir.github.io/issues/new?template=add-update.yml**
   (or go to the repository → **Issues** → **New issue** → **Add a website update**).
2. Choose the type, write a title and a date.
3. Optional: add the event or place, a short description and a link. A YouTube link plays directly on the site.
4. Optional: click in the **Photos or certificate** box and drag in your photos (JPG or PNG) or a PDF certificate. Wait for each upload to finish. The first photo becomes the cover. All photos in one form become one album.
5. Optional: in **Photo captions**, write one line per photo, in the same order.
6. Optional: in **Show on a research project**, pick a project to also show the photos beside it on the Research page.
7. Press **Create**.

Where things appear:

- **Gallery page**: every item with photos (or a YouTube link) becomes an album tile, grouped as research figures & posters, conferences & talks, fieldwork & lab, certificates & awards, and media & videos. The newest four also show in **Gallery** on the home page.
- **Achievements wall** (Gallery and About pages): every *Training or certificate* and *Award or recognition* item, shown as a framed certificate. Attach a photo or scan of the certificate to show the real one.
- **Research page**: photos of items where you picked a project.
- **Video archive** on the home page: any item with a YouTube link.

About two minutes later the item is on the **Highlights** page and in **Recent news** on the home page. The form replies with the link and closes itself. If something is wrong (for example a date it cannot read), the reply tells you what to fix.

This works from a phone too. Bookmark the form link.

### Add a publication

Open **https://github.com/mnkadir/mnkadir.github.io/issues/new?template=add-publication.yml**, fill in the title, the authors (in order, separated by commas), year, type and (ideally) the DOI link, and press **Create**. It is added to the Publications page under the right group (journal articles, preprints, conference proceedings, or talks & posters), to the publication count, and to Recent news. Your name is shown in bold and a **First author** tag is added automatically when you are first.

To hide an item from the page without deleting it, add `"hidden": true` to it in `data/publications.json`.

### Change or remove an item

Everything the forms add is stored in two small list files:

- `data/updates.json` — highlights and news
- `data/publications.json` — publications

Open the file on GitHub, click the pencil icon, change the text or delete the whole block for that item (from its `{` to its `}`, including the comma that separates it from its neighbour), and commit. Photos live in `assets/updates/`.

### Change other text

Open the relevant `.html` file on GitHub, click the pencil icon, edit the text and commit.

| Page | File |
| --- | --- |
| Home | `index.html` |
| About | `about.html` |
| Research | `research.html` |
| Publications | `publications.html` (list comes from `data/publications.json`) |
| Highlights | `highlights.html` (items come from `data/updates.json`) |
| Teaching | `teaching.html` |
| Contact | `contact.html` |

To change the profile photo, replace `assets/md-nurul-kadir.jpg` with a new square image using the same file name.

## How the forms work

- `.github/ISSUE_TEMPLATE/` holds the two forms.
- `.github/workflows/site-content.yml` runs when a form is submitted. It only acts on forms submitted by the repository owner, so other people cannot change the site.
- `.github/scripts/add_content.py` reads the form, shrinks photos to web size, removes hidden photo data such as GPS location, and updates the list files.

## Preview on your own computer

The pages load their lists from the `data` folder, so open the site through a small local server rather than by double-clicking a file. For example, with Python installed:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Sources

See [SOURCES.md](SOURCES.md) for the public profiles the content was compiled from.
