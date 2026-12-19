# Collist

Collist, from *collection list*: a collection manager in a single file. Download [`index.html`](index.html) and open it in a browser. Works offline, with no installation and no sign-up.

Language: **English** · [Русский](README.ru.md)

## Philosophy

A collection takes years to build and should survive a computer change, a service shutdown and shifts of fashion. That is why there are no accounts, servers or databases here: one HTML file, records live in your browser, and “Export” saves everything to JSON that reads fine without Collist. The simpler the format, the longer it lives.

Collist follows the [file over app](https://stephango.com/file-over-app) philosophy by Steph Ango (one of Obsidian's developers): apps are ephemeral, files remain. The app will someday become obsolete; your records, if they are in a simple readable format, will not.

## Format

One record is one line; a title is enough. `!type` goes at the start, `#tags` anywhere, `due:` and `rating:` are optional.

    !movie Arrival #sci-fi rating:9
    !series Twin Peaks #watching
    !anime Cowboy Bebop #to-watch
    !book Dune #sci-fi rating:9,5
    !bookmark Wikipedia https://en.wikipedia.org
    !finance Movie ticket 500 ₽ #expenses
    !task Return the library book due:2027-01-15 @Alex

A record can have several types at once: write `!book !movie` in a row, and the record lands in both.

Mentions: `@Alex` is slightly highlighted in the text and found by search as a plain word. A mention is an @ preceded by a space or the start of the line, so `mail@yandex.ru` stays an email. Mentions are clickable, like tags and types: a click puts @Alex into the search box and shows every record with this mention. Email addresses are clickable too: a click opens your mail client. While typing after `@`, Collist suggests names of already existing mentions: pick with the arrows, insert with Enter.

Movies, series, anime, books, music, pictures, bookmarks, expenses, tasks and any other lists are kept this way: one base instead of ten apps.

## Columns and rows

Left to right: Date, Checkbox, Title, Tags, Rating, Due. Date shows when the record was created and is dimmed so it does not distract from the content.

Types sit right before the title, and the titles of all rows start on the same vertical line, even when a record has no types.

Tags line up in one row right to left: the first tag at the right edge, those that do not fit are cut off on the left. Hover the mouse over the tags or the title, and a layer opens above the row with the full content: all tags and the whole title.

The width of the Title and Tags columns can be changed by dragging the border between the headers; the chosen width is remembered. The Date, Checkbox, Rating and Due columns stay at minimal width.

A pinned record sits at the bottom of the list, next to the search box, under any sorting.

## Search and order

As you type, Collist searches across words, tags, types and mentions. The query `#sci-fi rating:>=9` finds “Arrival” and “Dune”, `due:<2027` shows everything overdue, `@Alex` gathers records with this mention.

By default, records are ordered by creation date: the newest at the bottom, by the search box. Sorting by due date or rating puts records with a value at the bottom and keeps records without a value above; the sort direction changes the order only among the records that have a value.

A selected line is copied whole with `Ctrl+C`: the creation date and the record text.

With the `+` button above the search, a query can be saved, for example `#watching`, together with its sorting: picking a saved query brings back both the search and its sorting. Up to 5 saved queries; remove an unneeded one with the cross on it.

## Tasks and archive

Mark a done task with the checkbox; the record remembers the completion date. Select records and press `Del`: a dialog opens where the buttons are chosen with the left and right arrows and confirmed with Enter, for example “Archive”. Bring a record back by removing `#archive`. A double click opens the record for editing.

## Data

Everything is stored in your browser, so make backup copies. “Export” works in two formats: JSON and TXT.

JSON — a full copy of the collection: all records with all their properties, including dates, pinning and completion checkmarks. “Import” restores everything as a whole or adds records only.

TXT — what a human reads as is, and a convenient path for bulk entry: type records by hand in a plain txt file, one per line, keep to the markup, and import. Collist checks every line by the same rules as manual entry: if even one line has a markup error, the import is rejected entirely with the line number shown, so no junk gets into the collection. A creation date at the start of a line is recognized and does not get into the record text. TXT export outputs records exactly the way `Ctrl+C` copies them.

The markup understands both languages regardless of the interface language: `!книга` and `!book`, `#тег` and `#tag`, `рейтинг:9` and `rating:9`, `срок:2027-01-15` and `due:2027-01-15` all work.

### TXT markup: parts of a line

    2026-12-19 15:30:07 !movie Arrival #sci-fi rating:9 due:2027-01-15 @Alex

Left to right, though only the middle is required:

- **Creation date and time** — at the start of the line, `YYYY-MM-DD HH:MM:SS` or just `YYYY-MM-DD`. Optional: without it, the import moment becomes the creation date. As with `Ctrl+V` paste, the date is separated from the rest by a space.
- **Types** — `!type` at the start of a record, one or several in a row: `!book !movie`. There is no empty type: `!` with no word after it is an error.
- **Title** — the required part, everything after the types.
- **Tags** — `#tag` anywhere in the line, as many as you like. An empty tag, `#` with no word, is an error.
- **Rating** — `rating:number`, the decimal part after a comma: `rating:9`, `rating:9,5`. Not a number — `rating:good` — is an error.
- **Due** — `due:YYYY-MM-DD`, for example `due:2027-01-15`. Not a date — `due:tomorrow` — is an error.
- **Mention** — `@name`: an @ preceded by a space or the start of the line, after it letters or digits, at least one symbol.

Blank lines are skipped. A couple of subtleties, so that nothing surprises you: `mail@yandex.ru` in the text is an email, not a mention, and not an error; a line that accidentally starts with a valid date will be read as a creation date — start such a record with a type or a word if that is not what you meant.

A full file example:

    2026-12-19 15:30:07 !movie Arrival #sci-fi rating:9
    !book The Master and Margarita #read rating:10
    2026-12-01 !task Call @Alex due:2027-01-05
    !bookmark Wikipedia https://en.wikipedia.org
    !finance Movie ticket 500 ₽ #expenses

[MIT](LICENSE) · Thanks GPT Astra · [t.me/MrAiupov](https://t.me/MrAiupov)
