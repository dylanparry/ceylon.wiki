## Table of Contents

1. [toMatch]()
2. [toNotMatch]()
3. [toInclude]()
4. [toExclude]()
5. [toHaveLength]()
6. [toNotHaveLength]()
7. [toBeEmpty](#tobeempty)
8. [toNotBeEmpty](#tonotbeempty)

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

