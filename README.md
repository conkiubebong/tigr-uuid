# tigr-uuid

Portable Tigr UUID helpers modelled on the small, explicit API of Go's
`google/uuid` and Rust's `uuid` crate.

## Install and import

In your project, run `daomai install tigr-uuid`. The distribution exposes `uuid.tg` as `uuid`. Save this as `app.tg` and run `daomai run app.tg`.

```tigr
from uuid import uuid4_from_bytes, validate_uuid4_format

octets: list[int] = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
id = uuid4_from_bytes(octets)
assert validate_uuid4_format(id)
print(id)
```

This prints `00000000-0000-4000-8000-000000000000`.

Verified native test hosts: windows-x64, linux-x64.
The module has no external module dependency.

`uuid4()` returns a v4-shaped identifier using a portable process-local
sequence. For reproducible tests use `uuid4_from_seed(seed)`; for caller-owned
entropy use `uuid4_from_bytes(octets)`. The process-local generator is not a
cryptographic random source.

For a source checkout, run `daomai run --path . tests/smoke_test.tg`. You can also extract the release ZIP manually and pass its directory as `--path`.

## Licenses

- [LICENSE-MIT](LICENSE-MIT)
- [LICENSE-APACHE](LICENSE-APACHE)

## API reference

Import each symbol with `from uuid import <name>`.

| API | Behavior |
| --- | --- |
| `uuid4() -> str` | Return a canonical lowercase v4-shaped identifier from a process-local sequence. Use for non-cryptographic identifiers. |
| `uuid4_from_bytes(data: list[int]) -> str` | Format 16 supplied octets after setting version and variant bits. Copies the input and raises `ValueError` if its length differs from 16. |
| `uuid4_from_seed(seed: int) -> str` | Produce a repeatable identifier for a test seed without consulting the operating system RNG. |
| `validate_uuid4_format(u: str) -> bool` | Check lowercase hex, canonical dash positions, v4 version and variant bits. This validates format only. |
| `validate_many_uuid4(n: int) -> bool` | Generate and validate `n` process-local identifiers. For multiple samples, require at least one value different from the first. |


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

