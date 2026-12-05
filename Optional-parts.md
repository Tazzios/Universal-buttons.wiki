# Optional parts

Many content plugin tags have optional parameters. When a variable is left empty, you do not want an empty parameter such as `top=` in the tag. Put such parts between double square brackets `[[ ]]`.

## Rules

- A part between `[[` and `]]` is **left out completely** when a variable in it is empty (or only spaces).
- Otherwise the part is kept, **without the brackets**.
- When a part contains several variables, it is left out as soon as one of them is empty.
- A part without variables is always kept (without the brackets).
- Single brackets `[ ]` are normal text, so HTML and other text with brackets is not affected.
- Code without `[[ ]]` works exactly as before.

## Example

Code:

```
{cbprofile cblistname="%1"[[ top=%2]][[ order=%3]]}
```

| %1 | %2 | %3 | Result |
|---|---|---|---|
| test | | | `{cbprofile cblistname="test"}` |
| test | 5 | | `{cbprofile cblistname="test" top=5}` |
| test | 5 | desc | `{cbprofile cblistname="test" top=5 order=desc}` |

Note the space at the start of each part (`[[ top=%2]]`): it separates the parameter from the previous one, and disappears together with the part.

## In the plugin

The code of the CB profile example in the plugin, and what is inserted when only the first variable (Users) is filled in:

![Code with optional parts, and the inserted tag without them](https://github.com/Tazzios/Universal-buttons/blob/Joomla6/documentation/optional-parts.png?raw=true)

## Several variables in one part

```
{cbprofile username="%1"[[ imagewidth=%2 imageheight=%2]]}
```

Here `%2` is used twice; when it is empty, both `imagewidth` and `imageheight` are left out.

## Lists with an empty option

For an optional list, add an option with an empty value, for example `=(default)` in the list options. When that option is chosen, the part is left out.
