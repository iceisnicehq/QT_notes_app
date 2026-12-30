# Aurora Notes

Write and organize notes on Aurora OS. Pin the ones you use most, color-code them, and add tags. Your notes stay in a local SQLite database.

<p align="center">
  <a href="docs/screenshots/pinned-notes.png"><img src="docs/screenshots/pinned-notes.png" width="31%" alt="Three pinned notes above the rest of the list"></a>
  <a href="docs/screenshots/edit-tags.png"><img src="docs/screenshots/edit-tags.png" width="31%" alt="Editing My To-Do List with groceries, personal, and work selected"></a>
  <a href="docs/screenshots/color-order.png"><img src="docs/screenshots/color-order.png" width="31%" alt="Choosing the order of six note colors"></a>
</p>

## Features

- Search titles and text. Select several tags to show only notes that match all of them.
- Undo and redo edits, or duplicate a note to keep the original.
- Sort by title, date created or edited, title length, or text length. You can also set a custom color order.
- Long-press a note and tap others to pin, recolor, archive, or delete them together.
- Archive notes to hide them from the main list. You can restore deleted notes from Trash for 30 days.
- Choose a theme color and switch between English, Russian, German, French, Spanish, and Chinese.

## Import and export

Import or export notes as JSON or CSV. Exports include archived notes and skip notes in Trash. You can assign a tag to an entire import.

Use JSON to keep multiple tags separate. Reimporting a CSV file can merge them into a single tag.

## Development

The app uses Qt 5, QML, C++, and Sailfish Silica. Open [ru.template.Aurora_notes.pro](ru.template.Aurora_notes.pro) in the Aurora SDK to build it.

See also [QOwnNotes](https://github.com/pbek/QOwnNotes), [Notes](https://github.com/nuttyartist/notes), and [VNote](https://github.com/vnotex/vnote).
