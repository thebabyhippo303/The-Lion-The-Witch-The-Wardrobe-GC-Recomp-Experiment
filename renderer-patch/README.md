# Eye of Providence patch: inert indirect state on untextured draws

The Linux package in this repository uses Eye of Providence `v0.1.26` with one small, original patch to
`renderer/base/graphics/gxcore/src/tev.cpp`.

## Why

At the end of the title movie and when the opening level starts, *The Chronicles of Narnia* leaves TEV
indirect-stage flags set on some draws that have no resolved texture map (`key.textured == 0`). The shader
generator treated those flags as live indirect texturing and emitted a lookup into `tex0`, but an untextured
draw declares no texture bindings. Dawn rejected the generated WGSL (`unresolved value 'tex0'`) and the run
stopped.

The patch makes `indirect_live()` return false when the draw has no resolved texture map or no texture
generators. With no texture to sample, the indirect state cannot affect the picture, and the untextured draw
compiles without a `tex0` binding.

## Rebuilding

Apply the patch to a clean Eye of Providence `v0.1.26` source tree (thebabyhippo303/eye-of-providence):

```sh
patch -p1 < renderer-patch/indirect-untextured.patch
export CC=clang-20 CXX=clang++-20
python3 -IB tools/bootstrap.py --verify
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build --target sagas_live_graphics --parallel
```

The patched library is `build/renderer/base/native/sagas/libsagas_live_graphics.so` (GPL-3.0-only, like the
rest of Eye of Providence). Place it over `lib/libsagas_live_graphics.so` in an unpacked official Linux
`v0.1.26` tree and point the port build at that tree with `EOP_LOCAL_TREE=/absolute/path/to/tree`.
