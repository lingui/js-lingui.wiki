[ICU](http://site.icu-project.org/) (International Components for Unicode) defines message format for translation (see the [full grammar](http://icu-project.org/apiref/icu4j/com/ibm/icu/text/MessageFormat.html))

Parameters in ICU messages follow pattern `{argument [, type [, style ]]}`, where:
- `argument` is named variable provided to format function
- `type` defines how the `variable` should be formatted (e.g: `plural`, `select`)
- `style` provides additional information for formatting

Simple text:

`"Simple text"`

Variable substitution:

`"The result is {result}"`

## Argument types

### Plural

`{count, plural, one {book} other {books}}`

`#` is replaced by argument value. It's also possible to use variable substitution inside plural forms.

| Value of `count` | `{count, plural, one {# book} other {{count} books}` |
| --- | --- |
| 1 | 1 book |
| 5 | 5 books |

### Select

Select a form matching the value of argument:

| Value of `gender` | `{gender, select, male {He} female {She} other {They}}` |
| --- | --- |
| male | He |
| female | She |
| Other | They |
