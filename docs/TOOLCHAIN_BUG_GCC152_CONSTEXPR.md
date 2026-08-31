# GCC 15.2 silently truncates a large `constexpr` aggregate initializer

Bug report for the `xtensa-esp-elf` toolchain shipped with ESP-IDF 6.1.
Filed from this repository because `components/zectrix_epd` triggers it, but the
defect is in the compiler and is not specific to this project.

- **Component:** `xtensa-esp-elf` GCC (crosstool-NG `esp-15.2.0_20251204`)
- **Severity:** wrong code accepted silently — a `constexpr` object is
  initialized with the wrong value and no diagnostic is emitted
- **Where to file:** [espressif/crosstool-NG](https://github.com/espressif/crosstool-NG)
  (toolchain build) or [espressif/esp-idf](https://github.com/espressif/esp-idf)
  (as shipped in IDF 6.1); ultimately a GCC upstream issue

## Summary

A namespace-scope `constexpr std::array<uint8_t, 535>` with a 535-element brace
initializer is **silently truncated**. Bytes past a small prefix read back as
`0`. The truncation does not happen at the point of definition: an assertion
placed immediately after the definition sees the correct data, and the same
expression placed later in the same translation unit — after enough other
`constexpr` evaluation — sees the truncated value.

No warning or error is produced. The only symptom is that later
constant-evaluated code silently computes wrong answers.

## Environment

| | |
|---|---|
| Compiler | `xtensa-esp32s3-elf-g++`, `gcc version 15.2.0 (crosstool-NG esp-15.2.0_20251204)` |
| Target | `xtensa-esp-elf`, `-mcpu=esp32s3` |
| ESP-IDF | v6.1 (pins exactly one xtensa toolchain: `esp-15.2.0_20251204`) |
| Host | macOS 26.6.2, arm64 |
| Reference compiler | Apple clang 21.0.0, and Espressif `esp-clang` 21.1.3 targeting `xtensa-esp-elf` — **both correct** |

Reproduces at `-std=gnu++17`, `gnu++20`, `gnu++23` and `gnu++26`, and with both
`-fsigned-char` and `-funsigned-char`. `-fsyntax-only` is enough; no
optimisation level is required.

## Reproducer

Self-contained, no headers beyond `<array>`/`<cstdint>`. Save as `repro.cc`:

```cpp
// GCC silently truncates a large constexpr aggregate initializer.
//   xtensa-esp32s3-elf-g++ -std=gnu++17 -fsyntax-only repro.cc   -> 3 assertion failures
//   clang++               -std=gnu++17 -fsyntax-only repro.cc    -> only the 2 DIAG asserts
#include <array>
#include <cstddef>
#include <cstdint>

constexpr size_t N = 535;
constexpr size_t M = 32;

constexpr std::array<uint8_t, N> kBase = {{
    // 535 bytes of arbitrary data; any non-trivial content reproduces.
    0xA5, 0x4D, 0xCA, /* ... 529 more ... */ 0x27, 0xE6, 0x89,
}};

constexpr uint32_t Fnv(const std::array<uint8_t, N>& a) {
    uint32_t h = 2166136261u;
    for (uint8_t v : a) { h ^= v; h *= 16777619u; }
    return h;
}

// (1) EARLY probe: passes. kBase is intact here.
static_assert(Fnv(kBase) == 0x640D40DDu, "EARLY: kBase intact");

// Enough constexpr work to trigger the bug.
constexpr std::array<uint8_t, N> Derive(size_t k) {
    std::array<uint8_t, N> w = kBase;
    for (size_t i = 0; i < N; ++i) {
        w[i] = static_cast<uint8_t>(w[i] ^ static_cast<uint8_t>(k * 7 + i));
    }
    return w;
}
constexpr std::array<std::array<uint8_t, N>, M> MakeAll() {
    std::array<std::array<uint8_t, N>, M> all = {};
    for (size_t k = 0; k < M; ++k) { all[k] = Derive(k); }
    return all;
}
constexpr auto kAll = MakeAll();

// (2) PRIMARY SYMPTOM: fails under GCC, passes under clang.
constexpr bool Validate() {
    for (size_t k = 0; k < M; ++k) {
        for (size_t i = 0; i < N; ++i) {
            if (kAll[k][i] != static_cast<uint8_t>(kBase[i] ^ static_cast<uint8_t>(k * 7 + i))) {
                return false;
            }
        }
    }
    return true;
}
static_assert(Validate(), "derived tables consistent");

// (3) DIAGNOSTICS: assert an impossible value so the compiler prints the real one.
constexpr int LastNonZero() {
    for (int i = N - 1; i >= 0; --i) { if (kBase[i] != 0) { return i; } }
    return -1;
}
constexpr int SumBase() { int s = 0; for (uint8_t v : kBase) { s += v; } return s; }
static_assert(LastNonZero() == -1, "DIAG last non-zero index of kBase");
static_assert(SumBase() == -1, "DIAG total sum of kBase");

int main() {}
```

A generator for the full 535-byte body (Python, deterministic):

```python
import random; random.seed(7)
vals = [random.randrange(256) for _ in range(535)]
print('\n'.join('    ' + ', '.join(f'0x{v:02X}' for v in vals[i:i+12]) + ','
                for i in range(0, 535, 12)))
# reference values: FNV-1a = 0x640D40DD, last non-zero index = 534, sum = 66392
```

## Observed vs expected

Both `DIAG` assertions deliberately assert an impossible value so the compiler
prints what it actually computed.

**GCC 15.2 (wrong):**

```
repro.cc:94:23: error: static assertion failed: derived tables consistent
repro.cc:103:29: error: static assertion failed: DIAG last non-zero index of kBase
repro.cc:103:29: note: the comparison reduces to '(1 == -1)'
repro.cc:104:25: error: static assertion failed: DIAG total sum of kBase
repro.cc:104:25: note: the comparison reduces to '(367 == -1)'
```

**Apple clang 21 / esp-clang 21.1.3 (correct):**

```
repro.cc:103:29: note: expression evaluates to '534 == -1'
repro.cc:104:25: note: expression evaluates to '66392 == -1'
```

`Validate()` is **not** reported by clang — it passes, as it should.

So by the end of the translation unit GCC believes `kBase` retains only its
first two bytes (`LastNonZero()` = 1, sum 367 instead of 66392), while the
`EARLY` probe over the very same object passed a few lines earlier.

## Why this is a compiler bug, not bad source

1. **Three compilers disagree with GCC and agree with each other.** Apple clang
   and Espressif's own `esp-clang` (targeting `xtensa-esp-elf -mcpu=esp32s3`)
   both accept the code and read the full data.
2. **The same expression yields two different answers in one TU.** `Fnv(kBase)`
   passes early and the object is truncated later. Nothing writes to `kBase`;
   it is `constexpr`.
3. **Flag *order* changes the result.** Identical flags, different order:

   ```
   $ ... -fconstexpr-ops-limit=2000000000 -DX=1 -fsyntax-only repro.cc   # passes
   $ ... -DX=1 -fconstexpr-ops-limit=2000000000 -fsyntax-only repro.cc   # fails
   ```

   Results are deterministic per command line but shift with unrelated
   command-line changes, which points at allocation/GC timing inside the
   compiler rather than at the program's semantics.
4. **Reducing unrelated `constexpr` work makes it go away.** Deleting later
   parts of the TU restores the correct value with no change to the
   initializer.
5. **It is not the `constexpr` resource limits.** Lowering
   `-fconstexpr-ops-limit` produces a *loud* `operation count exceeds limit`
   diagnostic, as designed. At default limits there is no diagnostic at all —
   the value is just wrong. Raising `-fconstexpr-ops-limit`,
   `-fconstexpr-loop-limit` or `-fconstexpr-depth` alone does not help.

Point 5 is the important one: this is not a limit being hit, it is a limit
*not* being hit and the data being lost anyway.

## Access pattern is irrelevant

Truncated identically via `operator[]`, range-`for`, `.at()`, `.data()`, and
after copying the whole object. Only aggregates initialized from a large brace
initializer are affected; `constexpr` arrays *computed* by a `constexpr`
function are correct in the same TU.

## Workaround

Do not write one oversized brace initializer. Split the data into
smaller named chunks and assemble the array in a `constexpr` function:

```cpp
constexpr std::array<uint8_t, 7>  kAnalogConfig = {{ /* ... */ }};
constexpr std::array<uint8_t, 88> kTable0       = {{ /* ... */ }};
// ... kTable1 .. kTable5 ...

constexpr std::array<uint8_t, 535> MakeWaveform() {
    std::array<uint8_t, 535> w = {};
    size_t n = 0;
    for (uint8_t v : kAnalogConfig) { w[n++] = v; }
    for (uint8_t v : kTable0)       { w[n++] = v; }
    // ...
    return w;
}
constexpr auto kWaveform = MakeWaveform();
```

This is what `components/zectrix_epd/private_include/ssd2683_waveform.h` now
does — the 535 bytes are unchanged and an FNV-1a `static_assert` pins the
assembled result.

Two workarounds that do **not** work, and should not be relied on:

- Merely wrapping the same large initializer in a `constexpr` function. The
  truncation point moves but does not disappear.
- Any `-fconstexpr-*` or `--param=ggc-*` flag combination. Some combinations
  happen to compile, but the effect depends on flag order, so it is luck rather
  than a fix.

## Impact

Any project embedding a large lookup table as a `constexpr` aggregate is
exposed. The failure mode is the dangerous kind: with no `static_assert` over
the data, there is **no diagnostic at all** and a zero-filled table is compiled
into the image. Here it would have been a display waveform written to panel
hardware. A checksum assertion over the table is what turned this into a build
failure instead of a silent runtime defect, and is worth adding to any such
table.
