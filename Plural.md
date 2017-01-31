Component `Plural` allows defining plural forms for translated text.

Props:
- **value**: Values used in pluralization.
- **offset** (optional): Negative offset of value. Useful in phrases like: "You and 5 other guests" (where `count` is 6 and `offset` is 1)
- plural form props: **zero**, **one**, **two**, **few**, **many**, **other**. Only the valid ones for source language are required, the rest is ignored. Target languages defines plural forms in translations.
- exact number props: **_0**, **_1**, etc. (all props matching regex **_[0-9]+**). This prop is used for exact value matching, ignoring offset value. Prop **_0** is equivalent to `=0` category in [ICU message](ICU-message-format), e.g: `{count, plural, =0 {zero}}`.

```jsx
<Plural value={count} offset="1" _0="Zero" _1="One" one="You and one another" other="You and # others" />
// becomes {count, plural, offset:1 =0 {Zero} =1 {One} one {You and one another} other="You and # others"}
```