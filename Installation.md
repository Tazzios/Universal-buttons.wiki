# Installation

## Requirements

- Joomla 6.
- An editor that supports Joomla's editor buttons: TinyMCE, CodeMirror or "Editor - None". Other editors (such as JCE) may work but are not tested.

## Install

1. Download the plugin zip.
2. In the administrator go to **System → Install → Extensions** and upload the zip.
3. Go to **System → Manage → Plugins**, search for **Button - Universal buttons** and enable it.
4. Open the plugin to add your buttons (see [Configuring buttons](Configuring-buttons)).

A new install starts with two buttons: **Alert** and **Collapsible block**. More ready-made buttons are in the folder [Example buttons](https://github.com/Tazzios/Universal-buttons/tree/main/Example%20buttons); see [Examples](Examples).

## Update

Install the new zip over the old version, as above. Your buttons are kept: they are stored in the plugin settings, not in the files.

Tip: [export](Export-and-import) your buttons before updating, so you always have a copy.

## Upgrading from an older version

Since the Joomla 6 version the plugin uses Joomla's new plugin structure (`services/`, `src/`, `media/`). Install it with the Joomla installer, not by copying files: otherwise the class autoloading and the scripts in `media/` will not work. Old files such as `universalbuttons.php` in the plugin folder are no longer used.

## Language

The plugin has English (en-GB) and Dutch (nl-NL) language files. The texts in the dialog follow the language of the side where the editor is shown: the site language in the frontend, the administrator language in the backend.
