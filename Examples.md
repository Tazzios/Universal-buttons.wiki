# Examples

## Community Builder profile by username

Shows one or more CB profiles with the [cbprofile content plugin](https://github.com/Tazzios/cbmodulecontent/wiki/Content-plugin).

- **Button label**: CB profile (user)
- **Button icon**: user
- **Button style**: Dialog
- **Code**:

```
{cbprofile username="%1"[[ layout=%2]][[ imagewidth=%3 imageheight=%3]]}
```

| # | Label | Field type | Settings |
|---|---|---|---|
| %1 | Users | Database list (multiple) | Separator `\|`, searchable, required. Query below. |
| %2 | Layout | List | Options below, not required. |
| %3 | Image size | Text field | Not required. |

Query for %1:

```sql
SELECT username AS value, CONCAT(name, ' (', username, ')') AS text FROM #__users WHERE block = 0 ORDER BY name
```

List options for %2:

```
=(default)
div-avatar
text-avatar
div-default
text-default
```

Result, with the users admin and Bert and image size 50:

```
{cbprofile username="admin|Bert" imagewidth=50 imageheight=50}
```

## Community Builder list by list name

- **Button label**: CB list
- **Button icon**: user
- **Button style**: Dialog
- **Code**:

```
{cbprofile cblistname="%1"[[ top=%2]][[ order=%3]][[ layout=%4]][[ imagewidth=%5 imageheight=%5]]}
```

| # | Label | Field type | Settings |
|---|---|---|---|
| %1 | CB list | Database list | Searchable, required. Query below. |
| %2 | Number (top) | Text field | Not required. |
| %3 | Order | List | Options `=(default)`, `asc`, `desc`, `random`. |
| %4 | Layout | List | As in the example above. |
| %5 | Image size | Text field | Not required. |

Query for %1:

```sql
SELECT title AS value, title AS text FROM #__comprofiler_lists WHERE published = 1 ORDER BY ordering, title
```

Result, with list "all users" and number 5, the rest empty:

```
{cbprofile cblistname="all users" top=5}
```

## Text template

A button that inserts a standard block of text, without variables.

- **Button style**: Dialog
- **Code**: the text or HTML to insert.
- **Variables**: none. The text is inserted directly, without a dialog.

## Popup with a page of the site

- **Button style**: Popup
- **Relative URL**: `/home` or `index.php?option=com_content&view=article&id=1`
- **Component only**: Yes, to show the page without the template.
