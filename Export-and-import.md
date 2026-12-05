# Export and import

At the top of the plugin settings you find **Export / import**. Use it to copy buttons to another site, to share them, or to keep a backup.

## Export

1. Click **Export**. A list of all buttons opens, all checked.
2. Uncheck the buttons you do not want, or use **Select all** / **Select none**.
3. Click **Download**. You get a file `universalbuttons-YYYYMMDD.json` with the chosen buttons.

![Export panel with a checkbox per button](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/export.png?raw=true)

The export takes the buttons as they are in the form, **including changes that are not saved yet**.

## Import

1. Click **Import**. A panel opens.
2. Choose what happens with the current buttons:
   - **Add to the current buttons** (default): the imported buttons are added after the existing ones.
   - **Replace the current buttons**: the existing buttons are removed first. A warning is shown.
3. Click **Choose file...** and choose a file made with Export.
4. The settings are saved automatically and the page reloads with the imported buttons.

Ready-made files to import are in the folder [Example buttons](https://github.com/Tazzios/Universal-buttons/tree/main/Example%20buttons); see [Examples](Examples).

### Buttons with the same name

When you **add** buttons and the file contains buttons whose name already exists (ignoring case and surrounding spaces), nothing is saved yet. The panel lists those names and offers:

- **Skip duplicates**: import only the buttons with a new name. When there are none, nothing is imported.
- **Add all anyway**: import all buttons from the file.
- **Cancel**: import nothing.

![Import panel with the warning for buttons that already exist](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/import-duplicates.png?raw=true)

With **Replace** there is no check, because the current buttons are removed.

**Cancel** closes the panel without importing. The export and import panels close each other.

A file without buttons is refused with a message; nothing is changed.

Tip: export all buttons before you import with **Replace**, so you can go back.

## File format

```json
{
  "format": "universalbuttons",
  "version": 1,
  "buttons": {
    "buttons0": {
      "Buttonlabel": "CB list",
      "Buttonicon": "user",
      "style": "1",
      "code": "{cbprofile cblistname=\"%1\"[[ top=%2]]}",
      "variables": { "...": "..." }
    }
  }
}
```

The `buttons` part has the same structure as the plugin settings.
