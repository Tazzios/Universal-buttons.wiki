# Icons

The **Button icon** field is a text field with an icon picker below it. Click an icon to choose it, or type any icon name yourself.

![Icon picker below the Button icon field](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/icon-picker.png?raw=true)

## Which icons work where

The editors draw the icon of a button in different ways:

| Editor | Icon set |
|---|---|
| TinyMCE | TinyMCE's own icons (about 280). |
| CodeMirror, Editor - None (and editors that use Joomla's button layout) | Joomla's icon font, `icon-<name>` (about 380). |

The two sets only partly overlap. In the picker:

- **Solid border**: the icon exists in TinyMCE **and** in Joomla's icon font. It works in every editor. These are shown first.
- **Dashed border**: the icon only exists in TinyMCE. In other editors the button is shown without icon (text only). Hover the icon to see "only TinyMCE".
- **Filled button**: the icon that is chosen now.

The picker loads the icons of the TinyMCE version installed on your site (`media/vendor/tinymce/icons/default/icons.js`), so it always matches your Joomla version. When that file cannot be loaded, only the shared icons are shown.

## Typing a name

You can type any name. It works in TinyMCE when the name exists in TinyMCE's icon set, and in other editors when `icon-<name>` exists in Joomla's icon font. If you want the button to look the same everywhere, choose an icon with a solid border.
