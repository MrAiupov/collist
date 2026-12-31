# Collist

Language: **English** · [Русский](README.ru.md)

**Collist** (short for *collection list*) is a micro-note collection manager in a single HTML file, with local storage, encryption, and one field for both search and entry. It is designed for quick notes with labels: films, series and anime you have watched; books you have read; collections on any subject; medication logs, readings, habits and expenses. You can attach text notes, images, audio, video and other files to entries. Keep longer, full-length notes in Obsidian, Logseq or Notion if you like, and use Collist for the ongoing stream of short entries.

1. Download [index.html](index.html) and open it in a desktop browser. Collist works offline, with no installation or sign-up.
2. Choose a separate empty folder, give your space a name and click **Create space**. If you already have a collection, choose the folder containing `collist.zip`.
3. Type, for example, `@Alex recommended #watchlist !film Resident Evil (2026) rating:8` and press `Enter`. Later, typing `Alex` or `watchlist` is enough to find it, even if you have forgotten the film's title.

**Search and entry in one field.** Results appear as you type. Press `Enter` to add an entry; double-click an entry to edit it.

| Light theme | Dark theme |
|:---:|:---:|
| [![Collist — Light theme](/assets/screenshot-en-light.png)](/assets/screenshot-en-light.png) | [![Collist — Dark theme](/assets/screenshot-en-dark.png)](/assets/screenshot-en-dark.png) |

### Where your collection lives

The `index.html` file contains the app's HTML, CSS and JavaScript. Collist has no server of its own. Every change is saved immediately to [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), a local database in your browser. Collist writes changes to the folder you selected when it syncs through the [File System Access API](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access). To move to another computer, take [index.html](index.html) and the data folder with you.

**Without encryption**, anyone who can read the [browser database](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#client-side-databases) or the files in the folder can access the contents. **With [age](https://github.com/FiloSottile/age) encryption**, Collist protects entries, lists, history, conflicts and attachments in both locations. To search and display entries, Collist decrypts them in the tab's memory. Locking the screen with a PIN hides the interface but leaves the session open. To end the session, return to the space list or close the tab.

Collist is built around Steph Ango's [File over app](https://stephango.com/file-over-app) principle. Browsers and folder-access rules may change over the next 10, 20 or 30 years. Keep TXT and JSON backups outside your working folder. They can be read without Collist.

### One line per entry

A title is enough. Types (`!`), tags (`#`) and mentions (`@`) help you find entries by different criteria. From a search perspective, they are all labels; they differ in their prefixes and how they are used.

```text
!film Arrival #sci_fi rating:9
!series Twin Peaks #watching
!anime Cowboy Bebop #watchlist
!book Dune #sci_fi rating:9.5 !film
!music Concert 2027-01-12 @Lena
!bookmark Reference https://en.wikipedia.org https://en.wiktionary.org
!expenses Cinema ticket $12 #spending
!task !* Return the library book @Alex due:2027-01-15
```

The creation date appears on the left. Hover over it to see the time, if one was saved. Next comes the checkbox, if present, followed by the text in the order you entered it.

<details>
<summary>Entry syntax, autocomplete and links</summary>

- Types, tags and mentions can appear anywhere on a line. Separate them with spaces. The Dune entry above can be found by either `!book` or `!film`. A standalone `!` or `#` remains an ordinary character.
- Names can contain English and Russian letters, digits 0–9 and underscores within a word. Examples include `!sci_fi`, `#2027` and `@Alex_Smith`. In `#money,`, the comma remains ordinary text. `!film_` is recognised as the type `!film`, while `!_film` remains plain text.
- Put `@` at the beginning of a line or after a space. Type `@Al`, choose a familiar name with `↑` and `↓`, then press `Enter`. Collist also suggests types and tags. To save a new entry without accepting a suggestion, press `Ctrl+Enter`.
- Clicking an email address such as `mail@example.org` opens your email app. You can add several `https://` or `http://` links to an entry. Short site names appear in the line. Hover over a site name to see its full address. Copying a line preserves every URL in full.
- Ratings can use a decimal point or comma. A due date must be a calendar date in `YYYY-MM-DD` format. If you enter multiple ratings or due dates, the first value of each kind is used for sorting.
- Both `rating:9` and `рейтинг:9`, and `due:2027-01-15` and `срок:2027-01-15`, work in either interface language. Search also understands `type` / `тип` and `tag` / `тег`. Label names stay exactly as you enter them, so `!book` and `!книга` are different types.

</details>

### Search and order

Combine words and filters in any order, separated by spaces. Click a type, tag, mention or date to add it to the search. Click `?` to open the help.

| Search | Matches |
| --- | --- |
| `#sci_fi rating:>=9` | Arrival and Dune |
| `@Alex` | Entries mentioning Alex |
| `!*open due:2027-01` | Incomplete tasks due in January 2027 |
| `!book file:pdf` | Books with a PDF attached |
| `архив:да` | Archived entries only |

By default, entries are ordered from oldest to newest. Pinned entries stay at the bottom, next to the entry field. In search results, this rule applies to entries matching the query. When sorting by due date or rating, entries without a value stay at the top of their group. Click again to reverse the sort direction for the other entries.

**Overview** brings together all types, tags and mentions in a space. The number beside a label shows how many times it appears in entries, including archived ones. History and Conflicts are not included. Find a label in the Overview window and click it to open matching entries. In **Settings**, you can hide the Overview button from the top bar or restore it.

### Lists

Enter `!film`, choose a sort order and click `+`. Name the list “Movies” and choose an icon and color. If you set **Required attribute** to `!film`, simply open “Movies”, type `Resident Evil` and press `Enter`. Collist adds `!film Resident Evil`. You can use a tag, a mention or any text as the attribute, or leave the field empty.

You can save up to 30 lists in a space. Pinned lists appear beside the sort control. Open a list to restore its query and sort order. Searching within a list narrows the results. Click `×` beside the query to leave the list.

When the entry field is empty, the button in place of `+` opens **Lists**. This window is also available in Settings. You can rename a list, change its icon or color, reorder it or unpin it. Your entries remain unchanged.

### Working with your collection

<details>
<summary>Tasks, selection and the archive</summary>

Add `!*` as a separate word anywhere on a line. Check the box to record the completion date. `Ctrl+Space` toggles the checkbox for the selected tasks.

Click an entry to select it. Hold `Shift` to select a range or `Ctrl` (`⌘` on Mac) to select individual entries. The buttons next to `+` let you pin, unpin, archive or immediately delete the selected entries. Press `Del` to open the actions menu. Choose an action with `←` or `→`, confirm with `Enter` or close the menu with `Esc`.

**Archive** adds the tag `#архив`. Archived entries are hidden from the main list and appear above other entries in search results. Find them with `#архив`, select them and click **Unarchive**, or remove the tag while editing an entry.

`Ctrl+C` copies selected entries in display order, including their creation dates and original text. In the list, each press of `Ctrl+Z` undoes one action. The last 50 actions remain available until the page is reloaded. In the entry field, undo applies to text edits. On Mac, you can use `⌘` instead of `Ctrl` for copy and undo.

</details>

<details>
<summary>Attachments, text notes and the mini player</summary>

Click the paperclip while entering or editing an entry. In the **Add file** window, choose up to 10 different files, or click `txt` to write a longer note for the entry. Set the order with the arrows, click **Done** and press `Enter` to save the entry.

Click a file extension after the text. Collist previews text, images, audio and video; PDFs open in a separate tab. TXT files open in read-only mode. **Copy** copies the entire text. To edit it, click **Edit**, make your changes and click **Save**. Drag an edge or corner of the TXT window to resize it; its center stays in place. Double-click an edge to restore the original size. Audio and video have a mini player with S, M and L sizes. Files without a preview can be downloaded and opened in your usual app.

Collist stores only one copy of identical attachments. After an entry is deleted, its file remains as long as it is referenced by another entry, a version in History or an unresolved conflict. Once the last reference is gone, Collist deletes the local copy and, on sync, the file in the folder.

</details>

<details>
<summary>History and conflicts</summary>

**History** keeps the last 100 actions, including edits and deletions. Find an earlier entry, select the version you need, press `Del` and choose **Restore to collection**. If the current version still exists, it remains as a separate entry. Selected versions can be permanently deleted from History. `Ctrl+Z` cannot restore them.

**Conflicts** appear when the same entry is changed differently on two devices before they sync. You can also choose between an edited version and a deletion. Compare the versions and attachments, select the ones you want and press `Del`. You can restore multiple versions as separate entries. Versions removed from Conflicts, along with their attachments, are moved to History. If only one version remains, Collist accepts it automatically.

</details>

<details>
<summary>Spaces, sync and appearance</summary>

Click the icon showing your space name next to Collist to switch spaces. You can connect up to 10 spaces, each with its own folder, entries and lists. Each space can have a separate encryption password. Change its name, icon and icon color under **Settings → Spaces → Name and icon**. General settings let you choose a light or dark theme, one of eight accent colors, font size and language. You can pin frequently used buttons to the top bar.

The support reminder stays open until you click `×`. Once dismissed, it will not appear again in this browser for at least 30 days. The cooldown is shared across all spaces.

The folder contains `collist.zip` with entries, lists, history and conflicts. Attachments are stored separately in `attachments/`. On another device, Collist reads them as needed, for example when you open or download them. To share data between devices, sync the entire folder using a cloud drive or Syncthing.

By default, Collist checks the folder when you enter a space, after a page reload and every 15 minutes while the space is open and unlocked. You can choose a 30-minute, hourly, daily or manual sync interval. An amber dot on the sync button means there are unsynced changes. Sync changes to the folder before [clearing browser data](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria), or they will be lost. Before switching devices, click **Sync now** and wait for the folder to reach the other device.

</details>

<details>
<summary>Encryption, PIN and deleting a space</summary>

You can turn age encryption on or off under **Data and encryption**. Your password protects the key for the space. When you enter the password, Collist unlocks the key in a browser background thread (Web Worker). Turning encryption off leaves unencrypted copies in the database and folder. Existing exports and older cloud versions keep their original protection settings.

The space name, icon and color are visible in the space list before you sign in. Even an encrypted folder reveals the number and sizes of its files. For personal data, use a long, unique password and store it separately. A forgotten password cannot be recovered. [How to read your files with age without Collist](README-sync.md#reading-your-data-without-collist).

A **PIN** of 4–8 characters works only in this browser and does not encrypt the data. You can set, change or remove it under **PIN settings**. The lock button hides the screen immediately. Automatic locking starts after 5, 15, 30 or 60 minutes of inactivity. An optional hint of up to 50 characters is visible to everyone. If both protections are enabled, enter the PIN first and then the encryption password when opening the space.

Forgot your PIN? On the space selection screen, choose **Remove from list** and reconnect the same folder. This removes only the local link and PIN. Your data remains. Encrypted spaces still require the password.

By default, **Delete space** only disconnects the folder. If you also select the option to delete data, **Collist permanently deletes the local database and the entire folder, including attachments**. Your cloud drive may propagate the deletion to other devices.

</details>

<details>
<summary>Backups, export and bulk import</summary>

**Settings → Export** saves all entries in the current space, including archived entries. To include attachments, select **Include files · ZIP**. Export encryption is configured separately for each format. You can export unencrypted files even from an encrypted space.

- **JSON** preserves each entry's markup, dates, pins, completion states, lists and appearance settings. When importing, choose **Merge** to add entries to the existing ones, or **Replace all** to replace entries, lists and settings with the data from the file. To preserve History and Conflicts, copy the entire folder after syncing.
- **TXT** stores lines in the current sort order, as with `Ctrl+C`. Pins and checkbox states are not included. For bulk entry, prepare a UTF-8 file with one entry per line and choose **Import**.

```text
2026-12-19 15:30:07 !film Arrival #sci_fi rating:9
!book The Master and Margarita #read rating:10
2027-01-03 !task !* Return the library book due:2027-01-15
```

When importing TXT, a date at the beginning of a line (`YYYY-MM-DD HH:MM:SS` or `YYYY-MM-DD`) becomes the creation date. If there is no date, the import time is used. When pasting normally, the date remains part of the text. Blank lines are skipped. If a line contains a markup error, such as `rating:good` or `due:tomorrow`, Collist shows its line number and text. Fix the file and import it again. Nothing is added until the file is corrected.

</details>

### About the project

I came across [Notational Velocity](https://notational.net/) for Mac while working on Collist. It already had tagged notes [back in 2010](https://github.com/scrod/nv/wiki/FAQ%3A-Synchronization). Both apps use a single field for searching and entering notes, and a short line in the list can stand for a much longer note. In Collist, you can attach a TXT note as well as other files, with full encryption available.

The [age](https://github.com/FiloSottile/age/blob/main/LICENSE) encryption tool and the bundled [age-encryption](https://github.com/FiloSottile/typage/blob/main/LICENSE) library are distributed under the BSD-3-Clause license. `fflate`, `@noble/curves`, `@noble/ciphers`, `@noble/hashes`, `@noble/post-quantum` and `@scure/base` are distributed under the MIT license. The full license texts for the bundled libraries are included in [index.html](index.html).

To shorten links without network access, Collist includes the multi-label rules from the [Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat), distributed under the [MPL 2.0](https://mozilla.org/MPL/2.0/) license.

Thanks to GPT Astra for helping with development.

[MIT](LICENSE) · [Donate](https://messenger.sbrf.ru/sl/paW4Lya33dla5x35m) · [t.me/MrAiupov](https://t.me/MrAiupov)
