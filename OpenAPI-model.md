# Object model for OpenAPI specification

## Coding guidelines

- Model public API as TS interfaces, implement them separately. Do not expose implementation classes.
- Use `get()` / `set()` to expose primitive attributes. Implement validation in setters.
- Instead of collection attributes, model classes should expose a set of member functions

### Interface for an indexed collection of `Item` models

Basic version

```ts
readonly itemCount: number;
items(): IterableIterator<Item>;
itemAt(index: number): Item;
deleteItemAt(index: number): void;
clearItems(): void;
```

If you need to lookup / mutate the collection based on other attribute, add corresponding functions. For example, a list of servers can also be queried / mutated by using URLs.

```ts
getServer(url: string): Server | undefined;
getServerOrThrow(url: string): Server;
deleteServer(url: string): void;
```

### Interface for a set-like collection of `Item` models (i.e. set-like)

Basic version

```ts
readonly itemCount: number;
items(): IterableIterator<Item>;
hasItem(item: Item): boolean;
deleteItem(item: Item): void;
clearItems(): void;
```

### Interface for a key-based collection of `Item` models (i.e. map-like)

Basic version

```ts
readonly itemCount: number;
itemKeys(): IterableIterator<string>;
items(): IterableIterator<[strig, Item]>;
hasItem(key: string): boolean;
getItem(key: string): Item | undefined;
getItemOrThrow(key: string): Item;
deleteItem(key: string): void;
clearItems(): void;
```
