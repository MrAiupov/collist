# Collist

Collist, from *collection list*: a collection manager in a single file. Download [`index.html`](index.html) and open it in your browser. Works offline, no installation or registration.

Language: **English** · [Русский](README.ru.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshot-en-dark.png">
  <img alt="Collist — English interface" src="screenshot-en-light.png">
</picture>

## Philosophy

A collection takes years to build and must survive a computer change, a service shutdown and a change of taste. That is why there are no accounts, servers or databases here: one HTML file, your entries live in your browser, and the "Export" button saves everything to JSON or TXT that read fine without Collist. The simpler the format, the longer it lives.

Collist follows the [file over app](https://stephango.com/file-over-app) philosophy of Steph Ango (one of the developers of Obsidian): apps are ephemeral, files remain. An application will someday become obsolete; your notes, if kept in a simple readable format, will not.

## Format

One entry is one line, a title is enough. `!type` goes first, `#tags` anywhere, `due:` and `rating:` are optional.

    !movie Arrival #sci-fi rating:9
    !series Twin Peaks #watching
    !anime Cowboy Bebop #to-watch
    !book Dune #sci-fi rating:9,5
    !bookmark Wikipedia https://en.wikipedia.org
    !finance Movie ticket $15 #expenses
    !task Return a book to the library due:2027-01-15 @Alex

An entry can have several types: write `!book !movie` in a row, and the entry lands in both.

Mentions: `@Alex` is slightly highlighted in the text and found by search as an ordinary word. Mentions are clickable like tags and types: a click puts @Alex into the search field and shows all entries with this mention. A mention is an at sign preceded by a space or the start of the line, so `mail@example.com` stays an email. Email addresses are clickable too: a click opens the mail client. While typing after `@`, Collist suggests names of already existing mentions: pick with the arrows and insert with Enter.

This is how movies, series, anime, books, music, bookmarks, expenses, tasks and any other lists are kept: one base instead of ten apps.

## Columns and rows

Left to right: Date, Checkbox, Title, Tags, Rating, Due. The date shows when the entry was created and is muted so as not to distract from the content.

Types sit right before the title, and titles of all rows start on the same vertical line even when an entry has no types.

Tags line up in one row from right to left: the first tag at the right edge, the ones that do not fit are cut off on the left. Hover over the tags or the title, and a layer will unfold over the row with the full content: all tags and the whole title.

The width of the Title and Tags columns can be changed by dragging the border between the headers; the chosen width is remembered. The Date, Checkbox, Rating and Due columns stay at their minimal width.

A pinned entry stands at the bottom of the list, next to the search field, under any sorting.

## Search and order

As you type, Collist searches by words, tags, types and mentions. The query `#sci-fi rating:>=9` finds "Arrival" and "Dune", `due:<2027` shows everything overdue, `@Alex` gathers entries with this mention.

By default entries stand by creation date: new ones at the bottom, next to the search field. Sorting by due date or rating puts entries with a value at the bottom and keeps entries without one above; the sorting direction changes the order only among those that have a value.

A selected row is copied whole by `Ctrl+C`: the creation date and the text of the entry.

The `+` button above the search saves a query, for example `#watching`, together with its sorting: picking a saved query returns you to both the search and its sorting. Up to 5 saved queries in total; remove an unneeded one with the cross on it.

## Tasks and archive

Mark a done task with a checkmark, and the entry will remember the completion date. Select entries and press `Del`: a window opens where buttons are chosen with the left and right arrows and confirmed with Enter, for example "To archive". Return an entry by removing `#archive`. A double click opens the entry for editing.

## Data

Everything is stored in your browser, so make backups. The "Export" button works in two formats: JSON and TXT.

JSON is a full copy of the collection: all entries with all their properties, including dates, pinning and completion checkmarks. "Import" restores everything whole or adds only entries.

TXT is what a human reads as is, and a convenient path for mass entry: write the entries by hand in an ordinary txt file, one per line, following the markup, and import. Collist checks every line by the same rules as manual input: if at least one line has a markup error, the import is rejected entirely with the number of the offending line, so no junk gets into the collection. The creation date at the start of a line is recognized and does not get into the entry text. TXT export outputs entries exactly as `Ctrl+C` copies them.

The markup understands both languages regardless of the interface language: `!book` and `!книга`, `#tag` and `#тег`, `rating:9` and `рейтинг:9`, `due:2027-01-15` and `срок:2027-01-15` — both variants work.

### Line markup: elements of a line

    2026-12-19 15:30:07 !movie Arrival #sci-fi rating:9 due:2027-01-15 @Alex

Left to right, though only the middle is required:

- **Creation date and time** — at the start of the line, `YYYY-MM-DD HH:MM:SS` or just `YYYY-MM-DD`. The date is separated from the rest of the text by a space. In a line without a date, the import moment becomes the creation date.
- **Types** — `!type` at the start of the entry, one or more in a row: `!book !movie`. An empty type does not exist: a bare `!` is just an exclamation mark.
- **Title** — the required part, everything after the types.
- **Tags** — `#tag` anywhere in the line, as many as you like. An empty tag `#` is just a hash sign.
- **Rating** — `rating:number`, the decimal part with a comma: `rating:9`, `rating:9,5`. Not a number — `rating:good` — ERROR!
- **Due date** — `due:YYYY-MM-DD`, for example `due:2027-01-15`. Not a date — `due:tomorrow` — ERROR!
- **Mention** — `@name`: an at sign preceded by a space or the start of the line, followed by letters and digits, at least one character.

Empty lines are skipped. A couple of subtleties so as not to be surprised: `mail@example.com` in the text is an email, not a mention, and is not an error; a line that accidentally starts with a valid date will be understood as a creation date — start such an entry with a type or a word if that is not what you meant.

A whole-file example:

    2026-12-19 15:30:07 !movie Arrival #sci-fi rating:9
    !book The Master and Margarita #read rating:10
    2026-12-01 !task Call @Alex due:2027-01-05
    !bookmark Wikipedia https://en.wikipedia.org
    !finance Movie ticket $15 #expenses

[MIT](LICENSE) · Thanks GPT Astra · [t.me/MrAiupov](https://t.me/MrAiupov)
