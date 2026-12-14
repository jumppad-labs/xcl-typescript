---
created_date: "2026-11-17"
document_status: draft
project: xclconfig
spec: 20261116075333-82ea8cf0-typescript-object-and-entity-fields
plan: 20261116075333-82ea8cf0-typescript-object-and-entity-fields
---

# Object values and entity references

TypeScript entity types can now hold a setting whose value is an object described by a class of your own, a list or a map of such objects, and a reference to another block. Declare them with `@Attribute(() => Endpoint)`, `@Attribute([() => Endpoint])`, `@Attribute({ map: () => Endpoint })` or `@Attribute(() => Postgres)`. Lookups, state loads and events return these values as instances of your classes. A reference brings the referenced block's labels and metadata when the class declares a `@Label()` or `@Meta()` field. Encoding, printing, logs and diffs match Go.

> Derived from project xcl (jumppad-labs/xcl), spec/plan 20261116075333-82ea8cf0-typescript-object-and-entity-fields. See the project-level record for the full feature.

## What changed in this repo

- **`TypeSpec` gains `ClassThunk`** (`() => SomeClass`), now exported. `@Attribute` and `@Computed` accept it alone, or as the element of `[T]` or `{ map: T }`.
- **Schema.** A class with no label and no meta field is sent as an object value, its fields described as a nested block's are. A class with either is sent as an entity value, as a reference gives it. Registration refuses, naming class and field:
  - a sensitive object;
  - a class that holds itself;
  - an initializer that is not an instance of the class;
  - a class in a `@Func` signature;
  - `meta`/`disabled`/`depends_on` declared on an entity-valued class;
  - a default on a reference other than an empty list or map.
- **Hydration and records.**
  - Object values become instances of their class, element by element.
  - Entity values receive `@Meta` and `@Label` fields as the entity itself does.
  - Writing back keeps the engine's JSON for untouched values and writes an entity value's `meta`, `disabled` and `depends_on` envelope.
- **Tests.**
  - Unit tests for schema, hydration and records, and decorator-suite classes compiled under standard and legacy decorators.
  - `test/integration/object-values.test.ts`, `references.test.ts` and `website-examples.test.ts` against the real engine.
  - The `object_values` parity fixture (plain and typed lookups), plus a schema test. These skip only while the pinned xcl checkout lacks the fixture.
- **Docs.** A README "Object values and references" section, PARITY.md registry rows, and doc comments on `ClassThunk`, `TypeSpec`, `@Attribute`, `@Computed` and `@Sensitive`.

## Why

The same configuration should mean the same thing in TypeScript as in Go and Python. Until now, structured values and references could only be declared as nested blocks or as untyped data.

## Notes

- **Errors follow Go.** A missing required field inside an object literal is reported when the configuration is applied, and a reference is checked by its shape.
- **No provider for registered types.** Types registered from TypeScript have no provider, so their computed fields stay unset and they take no part in a diff, exactly as in Go.
- **Release order.** This release follows the API-reference release (PR #4). Merging after PR #4 will conflict on the doc comments in `src/decorators.ts` and `src/sensitive.ts`; keep this change's text.
