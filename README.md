# @jakehaitsma/pixi-ui

Unofficial fork of [Pixi UI](https://github.com/pixijs/ui) based on [multiline PR #287](https://github.com/pixijs/ui/pull/287) at 5a003d7. MIT licensed.

Install with `npm install @jakehaitsma/pixi-ui pixi.js@8`. Load your bitmap font before creating the field.

```ts
import { Input } from '@jakehaitsma/pixi-ui';
import { BitmapText, Graphics } from 'pixi.js';

const field = new Input({
    bg: new Graphics().rect(0, 0, 240, 90).fill({ alpha: 0 }),
    TextClass: BitmapText,
    textStyle: { fontFamily: 'MyBitmapFont', fontSize: 16 },
    multiline: true,
});
```

Omit `multiline` for single-line editing. In multiline mode Enter inserts a newline and Escape finishes editing. Both modes draw text on canvas while a hidden native field handles typing. Read and write `field.value` to manage the contents.
