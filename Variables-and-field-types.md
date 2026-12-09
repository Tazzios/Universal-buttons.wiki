# Variables and field types

Each variable of a dialog button becomes an input field in the dialog. The first variable replaces `%1` in the code, the second `%2`, and so on.

## Settings for every variable

| Setting | Meaning |
|---|---|
| Label | Label of the input field in the dialog. |
| Field type | See the table below. |
| Default value | Value the field starts with. For a list: the value of the option that is selected. For a multiple list: several values, separated by the separator. |
| Required | The dialog cannot be submitted while this field is empty. For a multiple list: at least one option must be chosen. |
| Searchable | Lists only. Shows a search box above the list that filters the options. |

![Settings of a variable with the field type Database list (multiple)](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/settings-variable.png?raw=true)

## Field types

| Field type | In the dialog | Extra settings |
|---|---|---|
| Automatic | A text area when the default value has more lines, otherwise a text field. | – |
| Text field | One line of text. | – |
| Text area | Several lines of text. | – |
| List | Choose one option. | List options |
| List (multiple) | Choose several options (checkboxes). | List options, Separator, Order of checking |
| Database list | Choose one option from a database query. | Query |
| Database list (multiple) | Choose several options from a database query (checkboxes). | Query, Separator, Order of checking |

### List options

One option per line. Use `value=Text` to show other text than the value that is inserted:

```
div-avatar
text-avatar
=(default)
asc=Ascending
```

A line `=(default)` gives an option with an empty value, useful together with [optional parts](Optional-parts).

### Separator

For the multiple types: placed between the chosen values, for example `,` or `|`. Example: with separator `|` and the options `admin` and `Bert` chosen, `%1` becomes `admin|Bert`.

### Order of checking

For the multiple types: yes or no, default no. With no, the chosen values are inserted in the order of the options. With yes, they are inserted in the order in which they were checked: unchecking a value removes it, and checking it again puts it at the end. Values in the default value start in the order given there (only values that exist as an option). Example: with separator `|`, checking `Bert` first and then `admin` gives `Bert|admin`.

### Query

One `SELECT` query with the columns `value` and `text`:

```sql
SELECT id AS value, title AS text FROM #__content WHERE state = 1 ORDER BY title
```

- `#__` is replaced by the table prefix of the site.
- Only a single `SELECT` statement is allowed: no `;`, no `INTO`, no `FOR UPDATE`.
- At most 1000 rows are shown.
- The query runs when the editor is loaded. **Everyone who may use the button sees the result**, so do not select data that those users should not see.
- When the query fails, the dialog shows a message instead of the list.
