# Naming And Basic Types

## Table Of Contents

- Google-style C++ naming
- Existing-project function-name exception
- Signed/unsigned size arithmetic
- Rust-style primitive aliases
- Namespace and header rules for aliases
- Type-use guidance

## Google-Style C++ Naming

Use these names for new project-internal C++ code unless the local project already has a stronger consistent style.

| Object | Style | Example | Note |
| --- | --- | --- | --- |
| File | `lower_snake_case` | `http_server.cc`, `packet_parser_test.cc` | Lowercase words with underscores. |
| Namespace | `lower_snake_case` | `namespace storage_engine {}` | Usually all lowercase. |
| Class / struct / union | `PascalCase` | `HttpServer`, `PacketHeader` | Type names use upper camel case. |
| Enum type | `PascalCase` | `enum class HttpStatus` | `enum class` names follow type-name style. |
| Concept | `PascalCase` | `Sortable`, `RangeLike` | Treat concept names like type names. |
| Type alias | `PascalCase` | `using CallbackList = ...;` | Aliases are type names. |
| Free/member function | `PascalCase` | `OpenFile()`, `CalculateSum()` | Including static member functions. |
| Accessor/mutator | `PascalCase` | `Count()`, `SetCount()` | Do not require `get_`/`set_`. |
| Local/ordinary variable | `lower_snake_case` | `file_size`, `user_name` | Includes parameters and ordinary non-member variables. |
| Function parameter | `lower_snake_case` | `input_path`, `max_retry` | Same as ordinary variables. |
| Non-static class member | `lower_snake_case_` | `file_path_`, `retry_count_` | Trailing underscore is expected for class data members. |
| Struct data member | usually `lower_snake_case` | `start_offset` | Keep consistency; exposed struct fields often do not use trailing underscore. |
| Static class variable | variable or constant style | `shared_state`, `kDefaultSize` | Depends on constness and semantic constancy. |
| Strong constant | `kPascalCase` | `kMaxConnections`, `kTimeoutMs` | Applies to `constexpr`, `constinit`, and strong semantic constants. |
| Namespace-level const | `kPascalCase` | `kDefaultBufferSize` | Classic Google constant style. |
| Enumerator | usually `kPascalCase` | `kOk`, `kNotFound` | Treat enum values as constants. |
| Macro | `ALL_CAPS_WITH_UNDERSCORES` | `PROJECT_ENABLE_LOGGING` | Prefer project prefix to avoid pollution. |
| Template type parameter | `PascalCase` | `typename ValueType` | Short `T`/`U` is acceptable when clear. |
| Non-type template parameter | `PascalCase` or semantic constant style | `int kSize`, `int Size` | Keep meaning and consistency. |
| Include guard | `ALL_CAPS_WITH_UNDERSCORES` | `PROJECT_MODULE_FOO_BAR_H_` | Usually ends with `_H_` or similar. |
| GoogleTest suite/case | `PascalCase` word phrase | `PacketParserTest`, `HandlesEmptyInput` | Keep readable test names. |

## Existing-Project Function Name Exception

If a project already consistently uses `snake_case` function names, keep that style. If the project mixes `snake_case` and `PascalCase`, choose the style that requires fewer changes to make the project consistent.

## Signed/Unsigned Size Arithmetic

Avoid mixing `size_t` or other unsigned sizes with signed values in arithmetic. When subtraction, deltas, offsets, or signed comparisons are needed, first convert to `std::ptrdiff_t` or the project alias `isize`.

## Rust-Style Primitive Alias Preference

For project-internal code, the default preference is Rust-style primitive names unless the project explicitly chooses otherwise:

```cpp
i8  i16  i32  i64
u8  u16  u32  u64
f32 f64
usize isize
byte
```

This preference applies to the basic type layer only. It does not imply renaming standard containers or common library types into Rust-like aliases. Accept `u64`, `usize`, and `byte`; do not default to aliases such as `str`, `vec`, `map`, or `opt`.

The preference means:

- new projects should usually accept and recommend these names;
- large refactors that intentionally unify basic type style should move toward this set;
- projects that already use this set should keep using it rather than mixing back to scattered `std::uint64_t`, `size_t`, or `float` spellings in internal code.

## Alias Definition Location

If a project decides to use these aliases, define them in the project main namespace, not in a separate `types` namespace.

Recommended header path examples:

```text
include/myproj/types.hpp
include/myproj/base/types.hpp
```

If the project already has a `base/` layer, prefer `base/types.hpp`.

Recommended content:

```cpp
#pragma once

#include <cstddef>
#include <cstdint>

namespace myproj {

using i8 = std::int8_t;
using i16 = std::int16_t;
using i32 = std::int32_t;
using i64 = std::int64_t;

using u8 = std::uint8_t;
using u16 = std::uint16_t;
using u32 = std::uint32_t;
using u64 = std::uint64_t;

using f32 = float;
using f64 = double;

using usize = std::size_t;
using isize = std::ptrdiff_t;

using byte = std::byte;

}  // namespace myproj
```

Required points:

- aliases must live in the project main namespace;
- do not create `namespace types`;
- in projects that adopt these aliases, project-internal headers and implementation files should uniformly include `types.hpp`; at minimum, any file using the aliases must include it explicitly rather than depending on transitive includes;
- keep files inside `namespace myproj {}` or `namespace myproj::submodule {}`.

## Header Rules

Headers may directly use project primitive aliases after including `types.hpp`:

```cpp
#pragma once

#include "myproj/types.hpp"

namespace myproj::book {

struct Entry {
    i32 price;
    u64 seq;
    usize size;
};

}  // namespace myproj::book
```

Headers must not contain:

```cpp
using namespace myproj;
using namespace std;
using namespace types;
```

Reasons:

- it pollutes includer scope;
- it increases name conflict risk;
- it hides errors;
- it makes headers less predictable.

Since the file should already live inside the project namespace or subnamespace, it usually does not need precise extra imports such as `using myproj::i32;`.

## Implementation File Rules

Implementation files should follow the same namespace path:

```cpp
#include "myproj/foo.hpp"
#include "myproj/types.hpp"

namespace myproj::feed {

void Process() {
    u64 seq = 0;
    usize n = 16;
}

}  // namespace myproj::feed
```

Do not normally write `using namespace myproj`. If the current scope is outside the project namespace, a few precise imports are allowed as exceptions:

```cpp
using myproj::i32;
using myproj::u64;
using myproj::usize;
```

This is an exception, not the main path.

## Type-Use Guidance

- Protocol, file format, and binary layout fields: prefer fixed-width aliases such as `u8`, `u16`, `u32`, `u64`, `i8`, `i16`, `i32`, `i64`.
- Container size, index, capacity, and non-negative size semantics: prefer `usize`.
- Difference, offset, and subtraction results: prefer `isize`.
- Floating point: prefer `f32` and `f64` unless an external API requires direct `float` or `double`.
- Raw byte buffers:
  - use `u8` when emphasizing numeric byte values;
  - use `byte` when emphasizing raw memory or byte views that should not be mistaken for normal integer arrays.

## Alias Boundary

Do not broadly rename the standard library:

```cpp
using str = std::string;
using vec = std::vector<int>;
using map = std::map<int, int>;
using opt = std::optional<int>;
```

This creates a private dialect, slows external readers, and makes standard documentation/examples less directly applicable.

One-sentence rule: if a project uses Rust-style primitive aliases, define `i8/i16/i32/i64`, `u8/u16/u32/u64`, `f32/f64`, `usize/isize`, and `byte` in the project main namespace; make project-internal headers and implementation files uniformly include `types.hpp` instead of relying on transitive includes; keep files inside project namespaces; forbid `using namespace` in headers; and do not add a separate `types` namespace.
