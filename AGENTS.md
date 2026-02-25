# Agents

## Cursor Cloud specific instructions

### Overview

Basalt is a C++17 Visual-Inertial Odometry (VIO) and Mapping system. It is a standalone native C++ application built with CMake — no external services (databases, web servers, etc.) are required.

### Compiler Compatibility

**GCC 11 is required** on Ubuntu 24.04. GCC 12+ introduces warnings (e.g. `-Werror=stringop-overflow`, `-Werror=missing-template-keyword`) that conflict with the project's `-Werror` flag, and the thirdparty CMake structure cannot propagate multi-word suppression flags correctly. GCC 13 also breaks Pangolin due to missing implicit `<cstdint>` includes.

Use `CXX_MARCH=x86-64` (not `native`) in cloud VMs to avoid illegal instruction issues on different CPU microarchitectures.

### Build Commands

```bash
CC=/usr/bin/gcc-11 CXX=/usr/bin/g++-11 cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCXX_MARCH=x86-64
make -j$(nproc)
```

### Testing

All 187 tests run via `ctest` in the build directory. No datasets or external services needed for unit tests.

### Lint

`clang-format` is used for C++ formatting. Run `scripts/clang-format-all.sh` or check with:
```bash
find include src test/src -iname "*.?pp" -o -iname "*.h" | xargs clang-format --dry-run --Werror
```

### Running the Application

The simulators (`basalt_vio_sim`, `basalt_mapper_sim`) can run without datasets:
```bash
./build/basalt_vio_sim --cam-calib data/euroc_ds_calib.json --marg-data /tmp/sim_marg_data --show-gui 0
./build/basalt_mapper_sim --cam-calib data/euroc_ds_calib.json --marg-data /tmp/sim_marg_data --show-gui 0
```

The full VIO/VO pipelines (`basalt_vio`, `basalt_opt_flow`, etc.) require downloading benchmark datasets (EuRoC, TUM-VI, KITTI). See `doc/VioMapping.md` and `doc/Vo.md`.
