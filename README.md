<div align="center">
  <img src="https://github.com/Devsh-Graphics-Programming/Nabla/raw/master/nabla-glow.svg" alt="Nabla" width="200" height="200" />
</div>

<p align="center">
  <a href="https://github.com/Devsh-Graphics-Programming/cmake-bundle-imports/actions/workflows/smoke.yml"><img src="https://github.com/Devsh-Graphics-Programming/cmake-bundle-imports/actions/workflows/smoke.yml/badge.svg" alt="build passing" /></a>
  <a href="#usage"><img src="https://img.shields.io/badge/CMake-4.2%2B-blue?logo=cmake" alt="CMake 4.2+" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache 2.0" /></a>
  <a href="https://discord.gg/krsBcABm7u"><img src="https://img.shields.io/discord/308323056592486420?label=discord&amp;logo=discord&amp;logoColor=white&amp;color=7289DA" alt="Join our Discord" /></a>
</p>

# CMake Bundle Imports

Bundle CMake `IMPORTED` dependencies with `install(EXPORT)` to ship a relocatable
C or C++ SDK, including dependencies from Conan 2.

## Why CMake does not re-export imported targets

`install(EXPORT)` knows where your own targets go because `install(TARGETS)`
tells it. An imported target points to files on the build machine. The project
might ship those files with the SDK or let the consumer find the dependency
again with `find_dependency()`.
[Brad King’s explanation on CMake Discourse](https://discourse.cmake.org/t/allow-export-of-imported-libraries/13088)

> Hang on. If CMake can’t guess where the files will end up, how do you know
> what to ship?

We don’t think that rules out re-exporting imported targets. The setup with
[cmake-conan](https://github.com/conan-io/cmake-conan) and
[CMakeConfigDeps](https://docs.conan.io/2/reference/tools/cmake/cmakeconfigdeps.html)
is one example where CMake already has the file paths and dependency links.
Once the project says “bundle these,” CMake can choose where the files go in
the SDK and write paths that still work when it moves. Why make each project
write its own install logic? **We’d like `install(EXPORT)` to offer bundling
as an opt-in.** [Conan 2 example](#conan-2-example)

## Usage

Use CMake 4.2 or newer to build the SDK.

### Conan 2 example

Say your library, `example`, uses fmt in its public headers. List fmt in your
Conan recipe and use `CMakeConfigDeps`. On the first `find_package()`,
`cmake-conan` runs `conan install`. `CMakeConfigDeps` generates `IMPORTED`
targets such as `fmt::fmt`. They already carry include directories, transitive
links, and per-configuration artifact paths through `IMPORTED_LOCATION` and,
where applicable, `IMPORTED_IMPLIB`.
See the [cmake-conan quickstart](https://github.com/conan-io/cmake-conan#quickstart-with-conan-20) and the [CMakeConfigDeps documentation](https://docs.conan.io/2/reference/tools/cmake/cmakeconfigdeps.html).

**The module uses the same imported targets you already link.** With the
native install rules alone, `cmake --install` ships `example` and
`ExampleTargets.cmake`. The export still references `fmt::fmt`. A consumer
using just that SDK hits a missing target when CMake generates its build.

```cmake
find_package(fmt CONFIG REQUIRED)
target_link_libraries(example PUBLIC fmt::fmt)

install(TARGETS example EXPORT ExampleTargets)
install(EXPORT ExampleTargets NAMESPACE Example:: DESTINATION lib/cmake/Example)

# What you'd have to write for a self-contained SDK
#   for each export set and configuration:
#     walk the install graph and follow transitive imports
#     keep the include directories and libraries consumers need
#     resolve imported configurations and collect runtime DLLs
#     install shared files once, even if several exports need them
#     recreate imported targets with paths relative to the SDK
#   load those definitions when the consumer loads the export

# sooo, do all that or...
#
# use our module and skip the madness!
include(cmake-bundle-imports/BundleImportedTargets.cmake)
```

With the module enabled, `cmake --install` also bundles fmt and makes
`fmt::fmt` available to the SDK consumer.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PROJECT_TOP_LEVEL_INCLUDES=/path/to/conan_provider.cmake
cmake --build build --config Release
cmake --install build --config Release --prefix sdk
```

The producer installs `ExampleConfig.cmake` with its usual include of
`ExampleTargets.cmake`. The consumer points `CMAKE_PREFIX_PATH` at the
installed SDK and builds without Conan.

```cmake
find_package(Example CONFIG REQUIRED)
target_link_libraries(app PRIVATE Example::example)
```

### Imported target visibility

`include()` is enough when each imported target has a single definition
visible from the top-level directory. If separate directories declare the
same imported target name, the install step can report an error like this.

```text
BundleImportedTargets found more than one definition of glm::glm-header-only.
```

This can happen when sibling directories call `find_package()` for the
same dependency. For packages resolved in subdirectories, use
`find_package(Dependency CONFIG REQUIRED GLOBAL)` at the first lookup or
configure the SDK producer with `-DCMAKE_FIND_PACKAGE_TARGETS_GLOBAL=ON`.

To set the variable in the top-level `CMakeLists.txt`, put
`set(CMAKE_FIND_PACKAGE_TARGETS_GLOBAL ON)` before the relevant
`find_package()` or `add_subdirectory()` calls. For targets declared directly
in subdirectories, create a single `IMPORTED GLOBAL` target.

## How it works

The module finds the export sets through the CMake File API. Each native
export loads a generated companion file with the imported target definitions.
Exports that share a dependency use the same installed files.

A private static library linked into a DLL stays out of the bundle unless an
installed target needs it independently. The module also bundles Windows DLLs
reported by CMake as runtime dependencies, including private imports.
Applications handle DLL lookup at startup.

The installer copies declared directories in full and preserves import
configuration mapping. It reports unsupported link expressions that compute
target names, opaque path expressions, and imported interface sources.

## Related work

- **CopyImportedTarget.cmake** gives projects a small helper for copying or
  installing the main artifact of a named imported target. The project still
  chooses the dependencies and defines their targets for consumers.
  [Module source](https://raw.githubusercontent.com/rpavlik/cmake-modules/master/CopyImportedTarget.cmake)
- **xcmake** can install named imported libraries, their Windows import
  libraries, and their header directories. You still have to walk the export
  set and define those imported targets for the installed SDK.
  [Install.cmake](https://raw.githubusercontent.com/spectral-compute/xcmake/master/scripts/Install.cmake)
- **Conan `full_deploy`** gives projects a cache-independent copy of their
  dependency packages, and Conan’s CMake generators can point to those copies.
  It deploys whole packages. Selecting dependencies for a specific CMake
  export set is a separate step.
  [Conan deployers](https://docs.conan.io/2/reference/extensions/deployers.html#full-deploy)
- **CMake `install(IMPORTED_RUNTIME_ARTIFACTS)`** installs runtime files for
  named imported targets. SDK headers, DLL import libraries, and exported
  target definitions require separate install rules.
  [CMake documentation](https://cmake.org/cmake/help/latest/command/install.html#imported-runtime-artifacts)

These tools handle parts of packaging an SDK. This module fills the gap in
`install(EXPORT)` by following the exported targets’ dependency graph and
installing the files and relocatable target definitions the consumer needs.
