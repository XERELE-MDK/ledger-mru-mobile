# File picker — code walkthrough

[← All features](../README.md) · [How it works](FUNCTIONALITY.md)

`MainActivity.kt`, channel `ledger/files`:

| Method | Answer | Dialog |
|---|---|---|
| `save(name, content, mime)` | `true`, or `false` if cancelled | `ACTION_CREATE_DOCUMENT`; `mime` (default `application/json`, `text/csv` for the CSV export) sets the file type |
| `open()` | the text, or `null` if cancelled | `ACTION_OPEN_DOCUMENT` |

- A second call while a dialog is open is refused (`busy`).
- `startActivityForResult`: `FlutterActivity` is not a `ComponentActivity`, so the newer API does not exist there.
