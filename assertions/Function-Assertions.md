## Table of Contents

1. [toThrow](#tothrow)
1. [toNotThrow](#tonotthrow)
1. [toIncludeKey](#toincludekey)
1. [toExcludeKey](#toexcludekey)
1. [toIncludeKeys](#toincludekeys)
1. [toExcludeKeys](#toexcludekeys)

***

## toThrow

```typescript
expect(item: Function).toThrow(error?: string, message?: string): this;
expect(item: Function).toThrow(error?: RegExp, message?: string): this;
expect(item: Function).toThrow(error?: Function, message?: string): this;
```

***

## toNotThrow

```typescript
expect(item: Function).toNotThrow(message?: string): this;
```

***

## toIncludeKey

```typescript
expect(item: Function).toIncludeKey(key: string, message?: string): this;
```

***

### Aliases

* toContainKey

***

## toExcludeKey

```typescript
expect(item: Function).toExcludeKey(key: string, message?: string): this;
```

### Aliases

* toNotIncludeKey
* toNotContainKey

***

## toIncludeKeys

```typescript
expect(item: Function).toIncludeKeys(key: string[], message?: string): this;
```

### Aliases

* toContainKeys

***

## toExcludeKeys

```typescript
expect(item: Function).toExcludeKeys(key: string[], message?: string): this;
```

### Aliases

* toNotIncludeKeys
* toNotContainKeys