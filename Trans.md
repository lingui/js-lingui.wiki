This component is essential for translation of text and rich text.

```jsx
import { Trans } from `react-trans`
```

Wrap text for translation in `<Trans>` component:

```jsx
<Trans>Text only</Trans>
```

It's possible to include variables:

```jsx
const answer = 42
<Trans>The answer is {answer}</Trans>
```

Components are supported too:

```jsx
<Trans>Read <a href="/more">more</a></Trans>
```

It's possible to combine variables and components:

```jsx
<Trans>New <a href="/new">messages: {count}</a></Trans>
```

## Advanced usage

It's possible to define message **ID** manually:

```jsx
<Trans id="msg.hello">Hello World</Trans>
```

Children are used as a **default** message when using custom **ID**. The component above is equivalent to one below:

```jsx
<Trans id="msg.hello" defaults="Hello World" />
```