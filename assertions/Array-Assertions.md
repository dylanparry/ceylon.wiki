## Table of Contents

1. [toInclude](#toinclude)
1. [toExclude](#toexclude)
1. [toIncludeKey](#toincludekey)
1. [toExcludeKey](#toexcludekey)
1. [toIncludeKeys](#toincludekeys)
1. [toExcludeKeys](#toexcludekeys)
1. [toHaveLength](#tohavelength)
1. [toNotHaveLength](#tonothavelength)
1. [toBeEmpty](#tobeempty)
1. [toNotBeEmpty](#tonotbeempty)

***

## toInclude

```typescript
expect(item: T[]).toInclude(value: T, message?: string): this;
```

Asserts that the array `item` includes `value`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toInclude(2);

expect([1, 2, 3]).toInclude(4); // Assertion Error
```

### Aliases

* toContain

***

## toExclude

```typescript
expect(item: T[]).toExclude(value: T, message?: string): this;
```

Asserts that the array `item` does not include `value`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toExclude(4);

expect([1, 2, 3]).toExclude(2); // Assertion Error
```

### Aliases

* toNotInclude
* toNotContain

***

## toIncludeKey

```typescript
expect(item: T[]).toIncludeKey(key: number, message?: string): this;
```

Asserts that the array `item` includes the `key`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toIncludeKey(0);

expect([1, 2, 3]).toIncludeKey(3); // Assertion Error
```

### Aliases

* toContainKey

***

## toExcludeKey

```typescript
expect(item: T[]).toExcludeKey(key: number, message?: string): this;
```

Asserts that the array `item` does not include the `key`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toExcludeKey(3);

expect([1, 2, 3]).toExcludeKey(0); // Assertion Error
```

### Aliases

* toNotIncludeKey
* toNotContainKey

***

## toIncludeKeys

```typescript
expect(item: T[]).toIncludeKeys(keys: number[], message?: string): this;
```

Asserts that the array `item` contains all of the `keys`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toIncludeKeys([0, 1, 2]);

expect([1, 2, 3]).toIncludeKeys([3, 4]); // Assertion Error
```

### Aliases

* toContainKeys

***

## toExcludeKeys

```typescript
expect(item: T[]).toExcludeKeys(keys: number[], message?: string): this;
```

Asserts that the array `item` does not contain any of the `keys`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toExcludeKeys([3, 4]);

expect([1, 2, 3]).toExcludeKeys([0, 1, 2]); // Assertion Error
```

### Aliases

* toNotIncludeKeys
* toNotContainKeys

***

## toHaveLength

```typescript
expect(item: T[]).toHaveLength(value: number, message?: string): this;
```

Asserts that the number of items contained in the array `item` is equal to `value`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toHaveLength(3);

expect([1, 2, 3]).toHaveLength(4); // Assertion Error
```

***

## toNotHaveLength

```typescript
expect(item: T[]).toNotHaveLength(value: number, message?: string): this;
```

Asserts that the number of items contained in the array `item` is no equal to `value`.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toNotHaveLength(4);

expect([1, 2, 3]).toNotHaveLength(3); // Assertion Error
```

***

## toBeEmpty

```typescript
expect(item: T[]).toBeEmpty(message?: string): this;
```

Asserts that the array `item` contains no items.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([]).toBeEmpty();

expect([1, 2, 3]).toBeEmpty(); // Assertion Error
```

***

## toNotBeEmpty

```typescript
expect(item: T[]).toNotBeEmpty(message?: string): this;
```

Asserts that the array `item` contains items.

Outputs an optional `message` in case of a failed assertion.

### Example

```typescript
expect([1, 2, 3]).toNotBeEmpty();

expect([]).toNotBeEmpty(); // Assertion Error
```