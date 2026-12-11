# tigr-uuid

UUID v4 generation, formatting, and validation for Tigr (RFC 4122). Pure-Tigr, no native dependencies. Runs on Windows x64 and Linux x64.

## Install

```
daomai install tigr-uuid
```

## Quick start

```tigr
import uuid

id = uuid.uuid4()
print(id)   # e.g. "550e8400-e29b-4d31-b456-426614174000"

ok = uuid.validate_uuid4_format(id)
print(ok)   # True
```

## API

### `uuid4() -> str`
Generate a random UUID version 4 (RFC 4122 §4.4). Returns a canonical lowercase `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx` string with version nibble `4` and variant bits `10xx`.

Note: the default entropy source is a portable process-local seed. For unpredictable identifiers, supply platform RNG bytes via `uuid4_from_bytes`.

### `uuid4_from_bytes(data: list[int]) -> str`
Build a UUID v4 from exactly 16 caller-provided bytes. Version and variant bits are applied; values are reduced to the octet range. Useful when the caller supplies OS-level entropy.

### `uuid4_from_seed(seed: int) -> str`
Build a deterministic UUID v4 from a 64-bit integer seed. Suitable for reproducible tests.

### `validate_uuid4_format(u: str) -> bool`
Structural validator: checks length, dash positions, hex digits, version nibble `4`, and variant nibble in `{8, 9, a, b}`.

### `validate_many_uuid4(n: int) -> bool`
Generate `n` UUIDs and validate each one, also checking that the values vary (detects a broken generator).

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
