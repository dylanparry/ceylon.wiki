## Table of Contents

1. [toMatch]()
1. [toNotMatch]()
1. [toInclude]()
1. [toExclude]()
1. [toHaveLength]()
1. [toNotHaveLength]()
1. [toBeEmpty](#tobeempty)
1. [toNotBeEmpty](#tonotbeempty)

## toMatch

```typescript
expect(item: string).toMatch(pattern: RegExp, message?: string): this;
```

## toNotMatch

```typescript
expect(item: string).toNotMatch(pattern: RegExp, message?: string): this;
```

## toInclude

```typescript
expect(item: string).toInclude(value: string, message?: string): this;
```

### Aliases

* toContain

## toExclude

```typescript
expect(item: string).toExclude(value: string, message?: string): this;
```

### Aliases

* toNotInclude
* toNotContain

## toHaveLength

```typescript
expect(item: string).toHaveLength(value: number, message?: string): this;
```

## toNotHaveLength

```typescript
expect(item: string).toNotHaveLength(value: number, message?: string): this;
```

## toBeEmpty

```typescript
expect(item: string).toBeEmpty(message?: string): this;
```

## toNotBeEmpty

```typescript
expect(item: string).toNotBeEmpty(message?: string): this;
```

