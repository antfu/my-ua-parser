# my-ua-parser

JavaScript library to detect Browser, Engine, OS, CPU, and Device type/model from User-Agent data with relatively small footprint (~17KB minified, ~6KB gzipped) that can be used in node.js (server-side).

## Install

```sh
pnpm i my-ua-parser
```

## Usage

```ts
import { parseUA } from 'my-ua-parser'

const result = parseUA(navigator.userAgent)
console.log(result.browser) // { name: 'Chrome', version: '113.0.0.0', major: '113' }
```

### Named parser functions

```ts
import {
  parseBrowser,
  parseCPU,
  parseDevice,
  parseEngine,
  parseOS,
  parseUA,
} from 'my-ua-parser'

const ua = 'Mozilla/5.0 (...)'

parseBrowser(ua)
parseCPU(ua)
parseDevice(ua)
parseEngine(ua)
parseOS(ua)
parseUA(ua)
```

### Extend regexes

```ts
import { BROWSER, parseUA } from 'my-ua-parser'

const customBrowser = [
  [/(mybrowser)\/([\w.]+)/i],
  [BROWSER.NAME, BROWSER.VERSION],
]

const result = parseUA('Mozilla/5.0 MyBrowser/1.3', {
  browser: customBrowser,
})
```

## API

### `parseUA(uastring?, extensions?)`

Returns:

```ts
interface IResult {
  ua: string
  browser: { name?: string, version?: string, major?: string }
  cpu: { architecture?: string }
  device: { model?: string, type?: string, vendor?: string }
  engine: { name?: string, version?: string }
  os: { name?: string, version?: string }
}
```

### `parseBrowser(uastring?, extensions?)`

Returns `{ name, version, major }`.

### `parseCPU(uastring?, extensions?)`

Returns `{ architecture }`.

### `parseDevice(uastring?, extensions?)`

Returns `{ model, type, vendor }`.

### `parseEngine(uastring?, extensions?)`

Returns `{ name, version }`.

### `parseOS(uastring?, extensions?)`

Returns `{ name, version }`.

## How To Contribute

* Fork and clone this repository
* Make some changes as required
* Write unit test to showcase its functionality
* Run the test suites to make sure it's not breaking anything `$ npm test`

## Credits

This library is a fork of [ua-parser-js](http://npm.im/ua-parser-js) by Faisal Salman.
The original library switched to a AGPL+commercial license, so this fork was created to keep the library
under the MIT license.

This fork was done at [commit](https://github.com/faisalman/ua-parser-js/commit/693a83de2e4cf8384f43f6a5831e58663c572580).

## License

[MIT License](./license.md)
