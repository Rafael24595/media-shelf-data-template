# media-shelf-data

The data of a personal media inventory: every movie, video game, book, technical book and TV
series owned, the items still pending manual review and the titles wanted. This repository
is a plain data store; nothing in it depends on a particular tool.

It follows the [media-shelf](https://github.com/Rafael24595/media-shelf) specification and
is meant to be created from the **media-shelf-data-template** repository: each owner keeps
their own copy, usually private.

## Getting started

1. On GitHub, open `media-shelf-data-template` and choose **Use this template → Create a new
   repository**. Make it private if the inventory is personal. The new repository is
   independent: it has no history of the template and no link to it.
2. Clone it and create the photo folder, which is never committed:

   ```text
   git clone <your repository> media-shelf-data
   mkdir media-shelf-data/.source
   ```

   Its subfolders (`pending/`, `review/`, `wishlist/`, `requests/`) are created when they are
   first used.
3. Clone [media-shelf](https://github.com/Rafael24595/media-shelf) next to it: it holds the
   definition of the files (`schema/schema.json`) and the agents that catalog items.
4. Get [media-shelf-ui](https://github.com/Rafael24595/media-shelf-ui) and write its
   configuration, pointing it to this repository:

   ```text
   media-shelf-ui init -data media-shelf-data/data -schema media-shelf/schema/schema.json -photos media-shelf-data/.source
   ```

5. Check that everything fits; it must report no errors:

   ```text
   media-shelf-ui validate
   ```

The files start empty, with their headers only. Rows are added from the web interface, from
the proposals of a reviewer or by hand, following the rules below.

## Layout

```text
README.md              this description
.gitignore             ignores .source/ and .images/
.gitattributes         keeps the data files with LF line endings on every system
data/                  the dataset (the "data folder" tools are pointed at)
  movies.csv           movies, one row per title owned           ids MOV-
  video_games.csv      video games, one row per title owned      ids GAM-
  books.csv            books, one row per title owned            ids BOK-
  technical_books.csv  technical books, one row per title owned  ids TEC-
  series.csv           TV series and miniseries                  ids SER-
  review_queue.csv     things the owner must check by hand       ids REV-
  wishlist.csv         titles the owner wants (not owned items)  ids WSH-
  shelf.json           manifest: the schema version the data follows
.source/               photos, never committed
  pending/             new photos to catalog
    processed/         photos whose items are all in the data or in the review queue
  review/              photos taken to answer review-queue entries
    processed/         photos whose entries are all closed
  wishlist/            pictures of wanted titles, sent with wish requests
    processed/         pictures whose request was applied or rejected
  requests/            review requests and proposals (one JSON file each)
.images/               images of each item, one folder per id (cover.<ext> is the cover);
                       local only for now, never committed
```

`review_queue.csv` holds unidentified items, ambiguous versions, box sets with unknown
contents, inferred data, items that need a new photo or a schema change. `wishlist.csv`
holds what the owner wants to buy; a wish is closed, never deleted, when it is bought or no
longer wanted.

## Definition

The columns, vocabularies and rules of every file are defined by the **media-shelf**
specification: `schema/schema.json` (machine-readable) and `docs/csv-schema.md`
(human-readable). `data/shelf.json` states which version of it this data follows:

```json
{ "schema_version": "ADR-0019" }
```

The data must always match that version. When the specification changes, the data is
migrated in a single commit that transforms the files and updates `schema_version`; the
previous state is the previous commit. Each change of the specification is an ADR in
media-shelf, and its *Migration* section says how to migrate; the migration programs are in
its `scripts/migrations/` folder, for example:

```text
go run ./scripts/migrations/adr_0019_wishlist <path to this repository>/data
```

## Format

- UTF-8 without BOM, comma-separated, minimal quoting (fields with commas, quotes or line
  breaks in double quotes; inner quotes doubled), LF line endings.
- Every file has its header, even when it has no rows.
- Multi-value fields use `|` with no surrounding spaces (e.g. `DVD|Blu-ray`).
- Dates are `YYYY-MM-DD` or `YYYY`; booleans are `true` / `false`.

## Rules for changing the data

1. **One row per title.** A title owned in several formats or editions is one row with several
   `formats` (or `platform` values for games). Look for the title before adding it.
2. **Ids** are `<PREFIX>-<NNNN>`, sequential per file, never reused or renumbered.
3. **Only values allowed by the schema** (formats, platforms, missing pieces, canonical genres
   and tags…). A value the schema does not allow means the specification must change first.
4. **Personal fields** (`consumed`, `rating`, `condition`, `missing_items`, `favorite`,
   `reviewed`) are set by the owner; `favorite` is `true`, `false` or empty (empty counts as
   `false`). `reviewed=true` means the owner checked the row against the physical copy; new
   rows start with `reviewed=false`.
5. **Never invent data.** Anything that cannot be confirmed goes to `review_queue.csv` as an
   open entry with a concrete question; entries are closed (`resolved`/`discarded`, with date
   and resolution), never deleted.
6. **Change only the rows you mean to change**, with a CSV-aware tool, never by retyping rows.
7. **Validate after every change**, e.g. with the media-shelf-ui validator, from this folder:

   ```text
   media-shelf-ui validate -data data -schema <media-shelf>/schema/schema.json
   ```

   It also checks that `data/shelf.json` matches the schema version. The media-shelf-ui web
   interface (configured with this repository's `data/` as its data folder) can be used to
   browse and edit the data; it validates every change and refuses to write while the
   versions differ.

## Photos

- **New items:** put the photos in `.source/pending/`. Once every item in a photo is either in
  the data or in the review queue, the photo moves to `.source/pending/processed/`.
- **Answers to review entries:** put the photos in `.source/review/`. Starting the file name
  with the entry id (`REV-0001.jpg`, `REV-0001_back.jpg`) ties it to that entry; without it,
  the entry is worked out from the photo and confirmed with the owner. The photo name is
  appended to the entry's `photo` column, and the photo moves to `.source/review/processed/`
  when all its entries are closed. The media-shelf-ui queue screen shows the photos and does
  both automatically when its `photos_dir` points to this `.source/` folder; it can also
  upload photos to `pending/` and `review/` (named after the entry) from the browser.
- **Wanted titles:** a picture of something wanted (a shop's page, a photo taken in a shop)
  goes in `.source/wishlist/` with a wish request; it moves to `.source/wishlist/processed/`
  once the request is applied or rejected. It is never cataloged: wishes are not owned items.
- The `photo` column holds file names, not paths; a name is looked up anywhere under
  `.source/`, so names must be unique (camera names are).
- Photos are never committed.

## Review requests and proposals

Reviewers (an assistant, a person, a script) do not change the data files by default: they
write a **proposal** — a list of operations (add a row, change fields, add or close review
entries) with the values they saw, their reasons and evidence — in a request file in
`.source/requests/`. The owner applies the operations they approve; the media-shelf-ui
*Propuestas* screen does it, validating each one and refusing those whose data changed in
between. The contract is `docs/review-requests.md` in the `media-shelf` repository
(`media-shelf-request/1`). Requests are working material and are not committed; the applied
changes are.

Free text in the data (`synopsis`, `notes`, tags) and commit messages are in English.
