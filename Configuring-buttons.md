# Configuring buttons

Open **System → Manage → Plugins → Button - Universal buttons**. Each button is a block in the **Buttons** list. Blocks can be collapsed to keep the overview; use the add, remove and move controls to manage them.

![Plugin settings with the collapsed buttons](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/settings-buttons.png?raw=true)

## Settings for every button

| Setting | Meaning |
|---|---|
| Button label | Text on the button. |
| Button icon | Icon on the button. Pick one from the grid or type a name. See [Icons](Icons). |
| User groups | Only these user groups see the button. Empty: everyone. |
| Button style | **Popup** or **Dialog** (see below). |

## Popup

Opens a page of your site in a popup.

| Setting | Meaning |
|---|---|
| Relative URL | Page shown in the popup, relative to the site, for example `index.php?option=com_content&view=article&id=1` or `/home`. |
| Component only | Load the page without the template (`tmpl=component`). May not work for every page. |
| Popup width / height | In pixels. The popup never gets bigger than the window. |

The popup always has a small **Open in new window** icon at the top right, next to the close button. It opens the same page as the popup in a new browser tab (with `tmpl=component` when **Component only** is on) and closes the popup.

![Popup with the open in new window icon next to the close button](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/popup.png?raw=true)

## Dialog

Inserts text or HTML in the editor.

| Setting | Meaning |
|---|---|
| Text or HTML to insert | The code that is inserted. Use `%1`, `%2`, ... for the values of the variables. Use `[[ ]]` for [optional parts](Optional-parts). |
| Variables | Input fields shown in the dialog. The first replaces `%1`, the second `%2`, and so on. See [Variables and field types](Variables-and-field-types). |

Without variables, the button inserts the code directly, without a dialog.

When the button has variables, clicking it opens a dialog with a field for each variable. **Insert** fills in the values and inserts the code; **Cancel**, Escape or the close button insert nothing.

![Dialog with a searchable database list (multiple), a list and a text field](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/dialog.png?raw=true)

### How values are filled in

- `%1` is variable 1, `%10` is variable 10 (not variable 1 followed by `0`).
- A `%` that is not followed by the number of an existing variable stays as it is, so `50% off` is safe.
- Values are inserted literally: a value that contains `%2` is not replaced again.
