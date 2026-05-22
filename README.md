# rocBLAS Trimmed Checkout

This repository was reduced from the ROCm `rocm-libraries` monorepo to the rocBLAS library and the local pieces it expects during a normal source build.

Kept content:

- `projects/rocblas`
- `shared/tensile`, used by rocBLAS when `BUILD_WITH_TENSILE=ON`
- `shared/ctest`, used only when rocBLAS CTest category integration is enabled
- `cmake/toolchains` and a small root CMake wrapper

All other ROCm library projects and DNN provider trees have been removed.

## Build

From the repository root:

```sh
cmake -S . -B build/rocblas-release -DROCM_LIBS_ENABLE_COMPONENTS=rocblas
cmake --build build/rocblas-release --target rocblas
```

You can also use the included preset when ROCm is installed in the expected location:

```sh
cmake --preset default:release
cmake --build --preset default
```

For a size-limited Git hosting service, push this trimmed tree as a fresh root commit or a new repository. Pushing the original monorepo history can still transfer deleted objects.
