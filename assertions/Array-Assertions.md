## Table of Contents

1. [toInclude](#toinclude)
2. [toExclude](#toexclude)
3. [toIncludeKey](#toincludekey)
4. [toExcludeKey](#toexcludekey)
5. [toIncludeKeys](#toincludekeys)
6. [toExcludeKeys](#toexcludekeys)
7. [toHaveLength](#tohavelength)
8. [toNotHaveLength](#tonothavelength)
9. [toBeEmpty](#tobeempty)
10. [toNotBeEmpty](#tonotbeempty)

## toInclude

```typescript
expect(item: T[]).toInclude(value: T, message?: string): this;
```

### Aliases

* toContain

## toExclude

```typescript
expect(item: T[]).toExclude(value: T, message?: string): this;
```

### Aliases

* toNotInclude
* toNotContain

## toIncludeKey

```typescript
expect(item: T[]).toIncludeKey(key: number, message?: string): this;
```

### Aliases

* toContainKey

## toExcludeKey

```typescript
expect(item: T[]).toExcludeKey(key: number, message?: string): this;
```

### Aliases

* toNotIncludeKey
* toNotContainKey

## toIncludeKeys

```typescript
expect(item: T[]).toIncludeKeys(keys: number[], message?: string): this;
```

### Aliases

* toContainKeys

## toExcludeKeys

```typescript
expect(item: T[]).toExcludeKeys(keys: number[], message?: string): this;
```

### Aliases

* toNotIncludeKeys
* toNotContainKeys

## toHaveLength

```typescript
expect(item: T[]).toHaveLength(value: number, message?: string): this;
```

## toNotHaveLength

```typescript
expect(item: T[]).toNotHaveLength(value: number, message?: string): this;
```

## toBeEmpty

```typescript
expect(item: T[]).toBeEmpty(message?: string): this;
```

## toNotBeEmpty

```typescript
expect(item: T[]).toNotBeEmpty(message?: string): this;
```
