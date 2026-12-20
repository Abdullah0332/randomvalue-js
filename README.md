# randomvalue-js

A small npm package without dependencies that returns random numbers, integers and booleans. It uses `Math.random()`.

## Install

```bash
npm install randomvalue-js
```

## Usage

```js
const random = require("randomvalue-js");

random(); // float from 0 up to 1, for example 0.6916960302530633
random(2, 10); // float from 2 up to 10

random.integer(2, 10); // integer from 2 to 9
random.float(2, 10); // float from 2 up to 10
random.bool(); // true or false
```

## API

| Function | Returns |
| --- | --- |
| `random(min, max)` | Float, same as `random.float` |
| `random.float(min, max)` | Float |
| `random.integer(min, max)` | Integer, rounded down |
| `random.bool()` | Boolean |

- `min` is inclusive and `max` is exclusive.
- With no arguments, `min` is 0 and `max` is 1. `random.integer()` without arguments therefore always returns 0.
- If only `min` is given, `max` is `min + 1`. If only `max` is given, `min` is `max - 1`.
- An error is thrown if `max` is smaller than `min`.

## Status and limitations

- Learning project from 2021. All code is in `index.js`.
- To include the upper limit in `random.integer`, pass `max + 1`.
- `Math.random()` is not cryptographically secure. Do not use this package for passwords, tokens or keys.

## Credits

The function names and the original documentation are based on [random](https://github.com/transitive-bullshit/random) by transitive-bullshit.
