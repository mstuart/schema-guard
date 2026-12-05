<div align="center">
  <img
    src="docs/assets/logo.svg"
    alt="schema-guard — Create lightweight runtime type guards from a plain object schema"
    width="720"
  >
</div>

<p align="center">
  <strong
    >Create lightweight runtime type guards from a plain object schema</strong
  >
</p>

<p align="center">
  <a href="https://github.com/mstuart/schema-guard/actions/workflows/main.yml"
    ><img
      src="https://github.com/mstuart/schema-guard/actions/workflows/main.yml/badge.svg"
      alt="CI"
    ></a
  >
  <a href="LICENSE"
    ><img
      src="https://img.shields.io/badge/license-MIT-blue.svg"
      alt="License: MIT"
    ></a
  >
  <a href="https://www.npmjs.com/package/schema-guard"
    ><img
      src="https://img.shields.io/npm/v/schema-guard?label=npm"
      alt="npm"
    ></a
  >
  <img
    src="https://img.shields.io/badge/node-%E2%89%A520-339933.svg"
    alt="Node 20+"
  >
  <a href="https://deepwiki.com/mstuart/schema-guard"
    ><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a
  >
  <a href="https://socket.dev/npm/package/schema-guard"
    ><img
      src="https://socket.dev/api/badge/npm/package/schema-guard"
      alt="Socket"
    ></a
  >
</p>

---

## Install

```sh
npm install schema-guard
```

## Usage

```js
import schemaGuard from "schema-guard";

const isUser = schemaGuard({
  name: "string",
  age: "number",
  email: "string?",
  tags: "string[]",
  active: "boolean",
});

isUser({ name: "Alice", age: 30, tags: ["admin"], active: true });
//=> true

isUser({ name: 123 });
//=> false
```

## API

### schemaGuard(schema)

Returns a type guard function `(value: unknown) => boolean`.

#### schema

Type: `object`

An object mapping property names to type strings.

Supported types: `string`, `number`, `boolean`, `bigint`, `symbol`, `function`, `object`, `array`.

Use `?` suffix for optional fields (accepts `undefined` and `null`):

```js
{
  email: "string?";
}
```

Use `[]` suffix for typed arrays:

```js
{
  tags: "string[]";
}
```

Only declared keys are checked. Extra properties on the input value do not cause failure.

**Limitations**: Nested object validation is not supported. Use `'object'` to check that a property is an object, but its shape will not be validated.

## Related

- [is-runtime](https://github.com/mstuart/is-runtime) - Detect the current JavaScript runtime environment

## License

MIT
