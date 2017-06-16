1. Install `babel-plugin-lingui-react` and `lingui-cli` as dev dependencies:

```shell
yarn add --dev babel-plugin-lingui-react lingui-cli
# npm install --save-dev babel-plugin-lingui-react lingui-cli
```

2. Install `lingui-react` as runtime dependency:

```shell
yarn add --dev lingui-react
# npm install --save-dev lingui-react
```

3. Add `lingui-react` preset to babel config:

```js
// .babelrc
{
  "presets": [
    "env",
    "react",
    "lingui-react"
  ]
}
```