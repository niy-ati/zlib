# zlib

[zlib](https://zlib.net/), the general-purpose compression library, imported directly into D via [ImportC](https://dlang.org/spec/importc.html). No hand-written bindings, zlib's own portable C source is vendored and parsed as-is.

```d
import zlib;

void main()
{
    ubyte[256] compressed;
    uLongf compressedLen = compressed.length;
    compress(compressed.ptr, &compressedLen, data.ptr, data.length);

    ubyte[256] decompressed;
    uLongf decompressedLen = decompressed.length;
    uncompress(decompressed.ptr, &decompressedLen, compressed.ptr, compressedLen);

    // use the rest of zlib's normal C API, called from D
}
```

## Requirements

None beyond a C compiler for ImportC's own preprocessing step. This package vendors zlib's actual C source (`zlib_src/`) and builds it directly, there's nothing to install separately.

## Why this works as a zero-wrapper package

The source files in `zlib_src/` are zlib's own, unmodified. ImportC parses `zlib.h` and compiles the `.c` files directly, so this package is always as current and complete as zlib's own C API. There is nothing to keep in sync by hand: if zlib changes a function signature, importing it from D picks that up with no new binding.

## Example

See `examples/roundtrip` for a real compress/decompress round trip: compress a string, decompress it back, and verify the result matches byte-for-byte.

Part of [SAOC 2026](https://gist.github.com/niy-ati/9d2c587a818711f3fc2f59e962d50ebc), ImportC: Zero-Wrapper Integration for Real-World C Libraries.
