## Table of Contents

1. [toBeA](#tobea)
2. [toNotBeA](#tonotbea)
3. [toInclude](#toinclude)
4. [toExclude](#toexclude)
5. [toIncludeKey](#toincludekey)
6. [toExcludeKey](#toexcludekey)
7. [toIncludeKeys](#toincludekeys)
8. [toExcludeKeys](#toexcludekeys)
9. [toBeEmpty](#tobeempty)
10. [toNotBeEmpty](#tonotbeempty)

## toBeA

```typescript
expect(item: Object).toBeA(constructor: Function, message?: string): this;
```

### Aliases

* toBeAn

## toNotBeA

```typescript
expect(item: Object).toNotBeA(constructor: Function, message?: string): this;
```

### Aliases

* toNotBeAn

## toInclude

```typescript
expect(item: Object).toInclude(value: Object, message?: string): this;
```

### Aliases

* toContain

## toExclude

```typescript
expect(item: Object).toExclude(value: Object, message?: string): this;
```

### Aliases

* toNotInclude
* toNotContain

## toIncludeKey

```typescript
expect(item: Object).toIncludeKey(key: string, message?: string): this;
```

### Aliases

* toContainKey

## toExcludeKey

```typescript
expect(item: Object).toExcludeKey(key: string, message?: string): this;
```

### Aliases

* toNotIncludeKey
* toNotContainKey

## toIncludeKeys

```typescript
expect(item: Object).toIncludeKeys(key: string[], message?: string): this;
```

### Aliases

* toContainKeys

## toExcludeKeys

```typescript
expect(item: Object).toExcludeKeys(key: string[], message?: string): this;
```

### Aliases

* toNotIncludeKeys
* toNotContainKeys

## toBeEmpty

```typescript
expect(item: Object).toBeEmpty(message?: string): this;
```

## toNotBeEmpty

```typescript
expect(item: Object).toNotBeEmpty(message?: string): this;
```
