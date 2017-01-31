Bundle of javascript tools for internationalisation (⚠️  **At this point, only React is supported**).

`js-lingui` consists of following packages:
- `react-trans` - React component for translation, pluralization and various forms (gender form, polite form, etc).
- `babel-plugin-transform-react-trans` - Transform components from `react-trans` to [ICU messages](ICU-message-format) and prepare for message extraction.
- `babel-plugin-extract-messages` - Extract messages from `react-trans` components into external file.

# Part I: Mark text for translation

The first part of internationalising applications is marking text for translation. It's usually done by wrapping strings into functions. React implementation uses several components: [`Trans`](Trans), [`Plural`](Plural) and `Select`.

## Translation

The main component is [`react-trans/Trans`](Trans), which is used for all translations. It's designed to be easy to use and supports variable substitution and also inline components:

```jsx
<Trans>January</Trans>

const name = "Fred"
<Trans>Hello, my name is {name}</Trans>

<Trans>See the <a href="/more">description</a> below.</Trans>
```

All heavy lifting is managed by `babel-plugin-transform-react-trans` which takes elements above and generate [ICU messages](ICU-message-format):

```jsx
<Trans>January</Trans>
// becomes <Trans id="January" />

const name = "Fred"
<Trans>Hello, my name is {name}</Trans>
// becomes <Trans id="Hello, my name is {name}" params={{ name }} />

<Trans>See the <a href="/more">description</a> below.</Trans>
// becomes <Trans id="See the <0>description</0> below." components={[<a href="/more" />]} />
```

There're two reasons why numeric indexes replace element types: first, translators don't have to worry about HTML tags, but the most important reason is that **change of component props doesn't affect message ID**. That means changing, e.g. `className`, doesn't require an update of translations (which is evident, but some JS libraries force you to do so).

## Pluralization

Plural forms are translated using [`react-trans/Plural`](Plural) component. It uses ICU plural categories, so it doesn't matter which language is used as a source one (for example, source language in gettext can only have two plural forms).

```jsx
const count = 42
<Plural value={count} zero={<strong>No books</strong>} one="# book" other="# books" />
// becomes "{count, plural, zero {<0>No Books</0>} one {# book} other {# books}}"
```

Depending on a language, following plural forms are recognised:

- zero
- one
- two
- few
- many
- other

## Gender and polite form

Some languages also use specific forms based on gender or politeness. Such phrases are translated using `react-trans/Select` component, which basically select the correct form based on variable:

```jsx
const gender = "male"
<Select value={gender} male="He is a programmes" female="She is a programmer" other="They is a programmer" />
// becomes "{gender, select, male {...} female {...} other {...}" (truncated)
```

Gender and polite forms are advanced concepts of internationalisation but result in more personal feeling from translated text.

# Part II: Extract messages

Next step is extracting generated messages into a file which is sent to translation service or directly to translators.

Babel plugin `babel-plugin-extract-messages` collects all messages and writes one JSON message catalogue per file.

# Part III: Loading message catalogues

The final step is load translated message catalogues into an application. Message catalogues are simple JSON files, so it depends on environment how these files are loaded (e.g: NodeJS, Webpack). However, once messages are loaded, it's necessary to wrap application to `react-trans/ProvideI18n` and provide `language` and `messages` props:

```jsx
const messages = loadJSON('./messages.json')
<ProvideI18n language="cs" messages={messages}>
   <App />
</ProvideI18n>
``` 

Now the app is ready, and all messages are going to be translated into the target language.
