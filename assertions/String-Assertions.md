## Table of Contents

1. [toMatch]()
1. [toNotMatch]()
1. [toInclude]()
1. [toExclude]()
1. [toHaveLength]()

***

## toMatch

```typescript
expect(item: string).toMatch(pattern: RegExp, message?: string): this;
```

Asserts that the string `item` matches the regular expression `pattern`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect('I am a string').toMatch(/^.*string$/);

expect('I am a string').toMatch(/^.*number$/); // Assertion Error
```

***

## toNotMatch

```typescript
expect(item: string).toNotMatch(pattern: RegExp, message?: string): this;
```

Asserts that the string `item` does not match the regular expression `pattern`.

Outputs an optional `message` in case of a failed assertion.

```typescript
expect('I am a string').toNotMatch(/^.*number$/);

expect('I am a string').toNotMatch(/^.*string$/); // Assertion Error
```

***

## toInclude

```typescript
expect(item: string).toInclude(value: string, message?: string): this;
```

Asserts that the string `item` contains the string `value`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect('I am a string').toInclude('am');

expect('I am a string').toInclude('not'); // Assertion Error
```

### Aliases

* toContain

***

## toExclude

```typescript
expect(item: string).toExclude(value: string, message?: string): this;
```

Asserts that the string `item` does not include the string `value`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect('I am a string').toExclude('not');

expect('I am a string').toExclude('am'); // Assertion Error
```

### Aliases

* toNotInclude
* toNotContain

***

## toHaveLength

```typescript
expect(item: string).toHaveLength(value: number, message?: string): this;
```

Asserts that the length of the string `item` is equal to `value`.

### Example

```typescript
expect('I am a string!').toHaveLength(14);

expect('I am a string!').toHaveLength(10); // Assertion Error
```