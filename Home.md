# Universal buttons

![Universal Buttons - Build your own editor buttons](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/universal-buttons-logo.png?raw=true)

Universal buttons is an editor button plugin (`editors-xtd`) for Joomla 6. It lets you add your own buttons below the editor, without writing code.

![Universal buttons in the CMS Content menu of TinyMCE](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/editor-buttons.png?raw=true)

A button can do one of two things:

- **Popup**: open a page of your site in a popup, for example a list of articles or a help page.
- **Dialog**: insert text or HTML in the editor. The text can contain variables; the dialog asks for their values before inserting.

Typical uses:

- Insert a content plugin tag, such as `{cbprofile username="admin"}`, without having to remember the syntax.
- Insert a standard block of text or HTML (a template).
- Let editors choose from a list of values, also from the database (users, categories, CB lists, ...).

## Features

- Any number of buttons, each with its own label, icon and user groups.
- Variable field types: text field, text area, list, list (multiple), database list, database list (multiple) (optionally in the order of checking).
- Searchable lists and required fields.
- [Optional parts](Optional-parts) with `[[ ]]`: left out when a variable is empty.
- [Icon picker](Icons) with the TinyMCE icons.
- [Export and import](Export-and-import) of buttons as a JSON file.
- English and Dutch language files.

## Pages

- [Installation](Installation)
- [Configuring buttons](Configuring-buttons)
- [Variables and field types](Variables-and-field-types)
- [Optional parts](Optional-parts)
- [Icons](Icons)
- [Export and import](Export-and-import)
- [Examples](Examples)
