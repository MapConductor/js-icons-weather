# @mapconductor/js-icons-weather

Weather map glyphs for MapConductor, framework-independent. Use them with the
containers of `@mapconductor/js-icons`. Vue apps import this package directly;
`react-icons-weather` re-exports it.

Moved out of react-icons-weather without changes, except that it imports
`@mapconductor/js-icons` instead of `@mapconductor/react-icons`.

```ts
import { PinGlyphIcon } from '@mapconductor/js-icons';
import { WeatherMapIcons } from '@mapconductor/js-icons-weather';

const marker = new PinGlyphIcon(WeatherMapIcons.rain, { fillColor: '#e53935', glyphColor: '#ffffff' });
```
