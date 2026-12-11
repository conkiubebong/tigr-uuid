# Module map

## Capabilities

Install `tigr-uuid` with `daomai install tigr-uuid` and import `uuid`. There are no external module dependencies. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Format caller-provided 16 bytes as canonical UUID v4 | `uuid4_from_bytes` | `uuid.tg` |
| Generate repeatable UUID fixtures or process-local identifiers | `uuid4_from_seed`, `uuid4`, `validate_many_uuid4` | `uuid.tg` |
| Check lowercase UUID v4 syntax, version and variant bits | `validate_uuid4_format` | `uuid.tg` |

The process-local generator is for non-cryptographic identifiers. Use `uuid4_from_bytes` with caller-provided entropy when randomness is required.

See the [consumer example](README.md#install-and-import).

Generated from the current .tg source tree for **tigr-uuid**.

- Distribution/import identifiers: `uuid`

## Source ownership

- `uuid.tg`

## Public API

- `uuid.tg` — `uuid4_from_bytes(data: list[int])`
- `uuid.tg` — `uuid4_from_seed(seed: int)`
- `uuid.tg` — `uuid4()`
- `uuid.tg` — `validate_many_uuid4(n: int)`
- `uuid.tg` — `validate_uuid4_format(u: str)`

## Dependencies

- No import edges found.
