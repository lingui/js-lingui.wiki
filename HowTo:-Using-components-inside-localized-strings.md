It's a common use case that localized string contains either simple HTML tags or React components. In Lingui the process is very seamless. 

Suppose we have a component:

```js
const Footer = ({ name }) => (
  <p>
    Contact our <a href="tel:123456789">customer support</a>
    or read the <Link to="/docs">documentation</Link>.
  </p>
)
```

If we want to translate it, all we need to do is wrap it in [Trans](https://github.com/lingui/js-lingui/wiki/Ref:-React#trans) component:

```js
import { Trans } from 'lingui-react'

const Footer = ({ name }) => (
  <p>
    <Trans>
      Contact our <a href="tel:123456789">customer support</a>
      or read the <Link to="/docs">documentation</Link>.
    </Trans>
  </p>
)
```

And that's it! ✨ 

## 🛠  Under the hood

Children of `Trans` component are converted into MessageFormat string using Babel plugin. In the example above, the localized string is:

`Contact our <0>customer support</0> or read the <1>documentation</1>.`

It has several advantages:

- both built-in tags and custom React components are supported
- change of props doesn't change the localized string (e.g simple change of class name doesn't require change of translations)