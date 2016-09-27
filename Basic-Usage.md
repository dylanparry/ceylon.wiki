## Table of Contents

1. [Referencing Ceylon](#referencing-ceylon)
    * [npm package](#npm-package)
    * [UMD build for using in browsers](#umd-build-for-using-in-browsers)
1. [Basic Assertions](#basic-assertions)
1. [Chaining Assertions](#chaining-assertions)

***

## Referencing Ceylon

### npm package

The easiest way to use Ceylon is to import it into your TypeScript or JavaScript project using the code below.

```typescript
// In TypeScript or ES6
import expect from 'ceylon';

// In CommonJS
const expect = require('ceylon');
```

There is no need to download or reference a TypeScript definition file as the source code for Ceylon is all written in TypeScript, and definition files are included within the NPM package.

### UMD build for using in browsers

Add the following code to your HTML file:

```html
<script src="https://unpkg.com/ceylon/lib/umd/ceylon.min.js"></script>
```

Ceylon is then exposed as `window.expect`.

***

## Basic Assertions

Here is a simple assertion that can be performed once you've referenced Ceylon:

```typescript
expect(1 + 1).toBe(2);
expect(1 + 2).toBe(3); // Throws an AssertionError
```

See the [full list of assertion types](./Assertions) for more details on the different types of assertions that can be made.

***

## Chaining Assertions

All assertions can be chained, for example:

```typescript
expect(100)
    .toExist()
    .toBeA('number')
    .toBeLessThan(200)
    .toBeGreaterThan(50)
    .toNotBe(90);
```