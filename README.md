# nilaix

`nilaix` collects Ny implementations of desktop widgets, editor integrations
and host control interfaces. Use the examples to study platform-specific
behavior or test a compiler change against application code. These sources
have individual dependencies and sit outside the supported SDK toolset.

Paths here are relative to this repository, mounted as `nilaix/` in
[NIL Framework](https://github.com/exec-software/exec-nil-framework).

## Layout

```text
src/           Ny UI, editor, platform wrapper and AI integration sources
experimental/  Examples with unavailable legacy dependencies
native/        C++ platform and window runtime code
examples/      Application examples
tests/         Ny and native UI fixtures
```

The framework build does not currently install `nilaix` as a cohesive library. Files
may require unfinished syntax, manually built native dependencies, or a
particular desktop platform.

The out-of-tree process and WebView bridges still use legacy `ml_*` DLL/FFI
identities. Ny-facing module and file names are canonicalized here, but those
external ABI names remain until compatible `ny_*` bridge exports exist.

## AI-related experiments

- `src/ai_control.ny` explores programmatic widget discovery and control.
  `experimental/ai_ui.ny` is quarantined because it depends on the unavailable
  legacy `nilagentcc` module.
- `src/ny_crash.ny` provides explicit helpers for writing `.nycrash` reports in
  an older INI-like format historically labeled NyData, including reports
  synthesized by a host from interpreter stderr. This is not NILData 1 and does
  not install a universal crash handler.
- `src/nycromicon_integration.ny` and `src/language_server.ny` contain editor
  integration experiments; they are distinct from the supported core-tool names
  `nilcompiler`, `nilinterpreter`, and `nillsp`.

The opt-in `nilinterpreter --ai` control server lives in `nilinterpreter`.
Its current limits are documented in
[`docs/design/NIL-0006-ai-module.md`](https://github.com/exec-software/exec-nil-framework/blob/master/docs/design/NIL-0006-ai-module.md).

Check the chosen example and its native dependencies on the target platform
before relying on a particular API.

## Source package

[NIL Framework](https://github.com/exec-software/exec-nil-framework) mounts this
unit at `nilaix`. The [Execute project](djinn.nilf-aix.nildata) and
[version](version) identify the source archive independently of SDK releases.

With the [Execute starter kit](https://github.com/exec-software/exec) CMake
driver installed, set `DJINN` to its `.execute/djinn.an` launcher. Run these
commands from this repository to inspect the unit and package its sources.

```sh
"$DJINN" inspect --project .
"$DJINN" package --project .
```

Find the archive in `.execute/djinn-void/packages/`. For integration testing,
use a framework checkout that pins this revision. The framework build supplies the shared toolchain. This component has no dedicated CMake target.
Run the following from the framework root with its build prerequisites installed.

```sh
python3 scripts/nilf_units.py verify
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

See the [source packaging decision](docs/design/NIL-0181-version-framework-source-units.md)
for provenance and compatibility checks. Submit source changes here and
update the framework pin in a separate review.

[Contributors](contributors.md) · [MIT license](LICENSE) · [Security](SECURITY.md) · [Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)
