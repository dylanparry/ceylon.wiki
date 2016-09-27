## Table of Contents

1. [toBeTrue](#tobetrue)
1. [toBeFalse](#tobefalse)

***

## toBeTrue

```typescript
expect(item: boolean).toBeTrue(message?: string): this;
```

Asserts that the tested `item` is `true`.

Outputs optional `message` in case of a failed assertion.

### Example

```typescript
expect(2 + 2 === 4).toBeTrue();

expect(2 + 2 === 5).toBeTrue(); // Assertion Error
```

***

## toBeFalse

```typescript
expect(item: boolean).toBeFalse(message?: string): this;
```

Asserts that the tested `item` is `false`.

Outputs optional `message` in case of a failed assertion.

### Example

```typescript
expect(2 + 2 === 5).toBeFalse();

expect(2 + 2 === 4).toBeFalse(); // Assertion Error
```