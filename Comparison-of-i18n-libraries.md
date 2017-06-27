⚠️  **This page is working draft, not finished comparison. If you're an author of i18n library and would like to help, feel free to open an issue.** 🙏 

# Basic overview

Name | Licence | JS | React
--- | --- | --- | ---
**js-lingui** | MIT | ✅ | ✅ |
[react-i18next](https://github.com/i18next/react-i18next) | MIT | ✅  | ✅ |
[react-intl](https://github.com/yahoo/react-intl) | BSD-3-Clause | ❌ | ✅ |

# Common example

Let's see how i18n libs translate the same component. This example is taken 
from [react-intl docs](https://github.com/yahoo/react-intl#example).

The message bellow will render as:

Hello **Arthur**, you have 42 unread messages.

(for `name = "Arthur"` and `unreadCount = 42`).

```jsx
// Initial version without any i18n
const PluralExample = ({ name, unreadCount }) => {
    return (
        <p>
          Hello <strong>{name}</strong>, 
          you have {unreadCount} {
            unreadCount === 1
            ? 'message'
            : 'messages'
          }
        </p>
    );
}
```

## js-lingui

Using `lingui-react`, all we need to do is wrap whole string in
[Trans](https://github.com/lingui/js-lingui/wiki/Ref:-React#trans) component,
format number using [NumberFormat](https://github.com/lingui/js-lingui/wiki/Ref:-React#numberformat)
and add correct pluralization using [Plural](https://github.com/lingui/js-lingui/wiki/Ref:-React#plural):

```jsx
const PluralExample = ({ name, unreadCount }) => {
    return (
        <p>
          <Trans id="welcome">
              Hello <strong>{name}</strong>,
              you have <NumberFormat value={unreadCount} /> <Plural 
                count={unreadCount} 
                one="message"
                other="messages"
              />
          </Trans>
        </p>
    );
}
```

Everything inside [Trans](https://github.com/lingui/js-lingui/wiki/Ref:-React#trans) 
component is converted to ICU MessageFormat:

```
Hello <0>{name}</0>, you have {unreadCount, number} {unreadCount, plural, one {message} other {messages}}
```

**Note 1**: Message ID is optional. `lingui-react` doesn't require to use IDs
for messages as it can use message itself. It was added only to match examples
from other libs.
 
**Note 2**: The example above matches `react-intl` for far comparison. However,
it would be more friendly for translatos if we used this message instead:

```
{unreadCount, plural,
 one {Hello <0>{name}</0>, you have {unreadCount, number} message}
 one {Hello <0>{name}</0>, you have {unreadCount, number} messages}
}
```

See the full [React tutorial](https://github.com/lingui/js-lingui/wiki/Tutorial:-React) for more examples.

## react-intl

Using `react-intl` the situation is a bit more complicated as we need to write
the message in ICU MessageFormat by ourselves:
```jsx
const PluralExample = ({ name, unreadCount }) => {
    return (
        <p>
            <FormattedMessage
                id="welcome"
                defaultMessage={`Hello {name}, you have {unreadCount, number} {unreadCount, plural,
                  one {message}
                  other {messages}
                }`}
                values={{name: <strong>{name}</strong>, unreadCount}}
            />
        </p>
    );
}
```

The only difference in the message is missing `<0>` tag around `{name}` placeholder.
It looks better and easier to keep tag outside message, but it works only in
simple cases as explained below.

## react-i18next

**WIP**: Missing part is how to use plurals with interpolated components.

`react-i18next` doesn't use ICU MessageFormat, but rather own format:

```jsx
const PluralExample = ({ name, unreadCount }) => {
  return (
    <div>
      <Interpolate i18nKey="ns:welcome" unreadCount={unreadCount} name={<strong>{name}</strong>} />
    </div>
  )
}
```

Since `react-i18next` uses own format, plurals are defined in separate messages:

`Hello {{name}} you have {{unreadCount}} message`

and

`Hello {{name}} you have {{unreadCount}} messages`.

# Advantages of Lingui

Let's diverge from the example and see what `js-lingui` offers over other libs.

## HTML/Components inside messages

Both `react-intl` and `react-i18next` have basic support for html and React
components inside messages. However, both libs suffer from the same flaw
([Question on SO - react-i18next](https://stackoverflow.com/questions/43587838/react-i18next-interpolation-of-link-in-html-tag-in-the-middle-of-the-text), 
[GitHub issue - react-intl](https://github.com/yahoo/react-intl/issues/513)). They can't 
translate text inside interpolated component in one message.

Given the basic example: ```<p>Read <Link to="/docs">more</Link>.</p>```, both
libs would create two messages: `Read {link}.` and `more`. This is really
painful for translators and it can lead to many errors.

`lingui-react` has full support for any component inside message. See the
[HowTo: Using components inside localized strings](https://github.com/lingui/js-lingui/wiki/HowTo:-Using-components-inside-localized-strings)
for more info.

## Writing messages

`react-i18next` uses message IDs and the actual message is stored in another
file. It makes it a bit difficult for developers to read source code when
all texts are replaced with constants.

On the other hand, `react-intl` supports `defaultMessage` prop so developers
are able to see the actual message (at least for default language). However,
messages need to be written by hand. ICU MessageFormat might be very powerful
and flexible, but it can also become pretty difficult to write.

`lingui-react` solves this problem by using i18n components, which represent
parts of MessageFormat syntax. [Plural](https://github.com/lingui/js-lingui/wiki/Ref:-React#plural)
component represents `{var, plural, ...forms}`,
[NumberFormat](https://github.com/lingui/js-lingui/wiki/Ref:-React#numberformat)
represents `{var, number}` and so on. A developer doesn't need
to know ICU MessageFormat to use `lingui-react`, although it's useful to have
a knowledge of it.
