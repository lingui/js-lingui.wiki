🛠 **This page is a working draft**

# Basic overview

Name | Licence | JS | React
--- | --- | --- | ---
**js-lingui** | MIT | ✅ | ✅ |
[react-i18next](https://github.com/i18next/react-i18next) | MIT | ✅ [1] | ✅ |
[react-intl](https://github.com/yahoo/react-intl) | BSD-3-Clause | ❌ | ✅ |
[polygot.js](https://github.com/airbnb/polyglot.js) | ✅ | ⚠️ [2] |

## Javascript

Javascript API (or Vanilla JS) can be used both in browser and node.js. Doesn't require any JS framework (jQuery, Angular, React, ...) to run.

It's useful if library support Vanilla JS, because it can serve as a base for framework-specific bindings (e.g lingui-react uses lingui-i18n under the hood)

## React

Every JS function can be used inside React Components, so if library supports Vanilla JS it can be also used along with React (this is the case of polygot.js).

React Components can optimize rendering of translated strings and re-render when necessary.

Take a look at following examples:

```js
// example with Vanilla JS translation function
const Page = ({ count }) => (
  <div>
    {t('{count, plural, one {# book} other {# books}}', { count })}
  </div>
)

// example with lingui-react
const PageOptimized = ({ count }) => (
  <div>
    <Plural value={count} one="# book" other="# books" />
  </div>
)
```

The message being translated is in both cases `{count, plural, one {# book} other {# books}}`.

Both components will re-render on every change of `count` variable. However, only `PageOptimized` will re-render also on change of language or translation. `Plural` component contains another logic which watches for changes in active language or message catalog.

Also, `Page` has to parse and interpolate string on every render. `PageOptimized` will parse message only once and interpolate on every render. Using compiled message catalog it won't even need to parse and interpolate during runtime - it'll return translated message with single method call in constant time.