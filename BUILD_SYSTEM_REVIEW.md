# CCL Build System Review

Review date: 6 November 2026. Reviewed project revision: `bcbe8738`.

Contents:

- [Summary](#1-summary)
- [Scope, requirements, and terms](#2-scope-and-interpretation)
- [Current build and test workflows](#3-current-build-and-test-workflows)
- [Evidence from existing builds and tests](#4-evidence-from-existing-builds-and-tests)
- [Problems in the current implementation](#5-problems-in-the-current-implementation)
- [Development environment choices](#6-development-environment-choices)
- [CMake and Python packaging choices](#7-native-build-and-python-packaging-choices)
- [Distribution choices](#8-distribution-choices)
- [SWIG and binding alternatives](#9-swig-and-binding-alternatives)
- [Source-install requirements and wheel counts](#10-reducing-source-install-requirements-and-wheel-counts)
- [Decisions and verification before changes](#11-decisions-and-verification-before-changes)
- [Sources](#12-sources)

## 1. Summary

CCL needs a native build because its Python package uses numerical C code,
GSL, FFTW, and generated Python bindings. Some optional scientific integrations
also need C++ or Fortran toolchains. Those requirements do not disappear when
the environment manager, Python build backend, binding technology, or distribution
channel changes.

The strongest recommendation is to **make the existing builds reliable and
consistent before replacing tools or reducing distribution options**.

| Question | Conclusion |
| --- | --- |
| Is Conda justified? | Yes as a recommended development environment that supplies native scientific dependencies. It is not an inherent requirement for building or using CCL. |
| Is CMake justified? | Yes for the native build currently implemented. The main problems are outdated configuration and custom Python packaging code, not the existence of CMake. |
| Would scikit-build help? | `scikit-build-core` is a strong candidate if it replaces the custom setuptools/CMake orchestration. Adding it while retaining that orchestration would provide little benefit. |
| Would other tools simplify setup? | Conda locks and Pixi could simplify repeatable development setup. Meson is a credible but larger native-build migration. uv is useful when native dependencies are supplied separately. |
| Would conda-forge-only distribution simplify maintenance? | It would remove CCL's own portable-wheel production, but not native builds, testing, Python packaging, or conda-forge recipe maintenance. It also changes which users can install new releases easily. |
| Would replacing SWIG simplify CCL? | Possibly the binding implementation, but not automatically the build. Cython is the strongest replacement candidate; retaining SWIG is the lower-risk starting point. |

Recommended order:

1. Verify the actual interpreter, compiler, and native libraries used by developers and CI; separate core CCL validation from optional integrations.
2. Test installed wheels and source distributions outside the checkout, in addition to the existing scientific tests.
3. Evaluate `scikit-build-core` while retaining CMake and SWIG, with the goal of deleting custom build/copy code and simplifying the conda-forge recipe.
4. Evaluate environment-management changes separately, rather than changing the Python build backend and environment manager together.
5. Decide distribution policy from user requirements and measured release-maintenance cost.
6. Consider a binding replacement only if its maintenance benefit justifies a separate, substantial migration.

These are recommendations, not decisions already approved for implementation.
The relative importance of pip access, maintainer workload, native C
installation, and contributor convenience remains unsettled.

## 2. Scope And Interpretation

### 2.1 What was examined

This review examined:

- Project build, packaging, environment, workflow, and installation files.
- Relevant build and binding history.
- Selected actual GitHub Actions runs, not only workflow configuration.
- The active developer environment and existing compiled artifacts.
- The current conda-forge feedstock and public package records.
- Official documentation for alternative environment, build, and binding tools.
- Representative tests run against the existing Python extension.

The local checkout, recent CI runs, and published releases are different sources
of evidence. A successful historical release does not establish that the current
checkout builds correctly. An existing local extension can work even when a
clean build or an installed wheel would fail.

### 2.2 Project requirements already documented

The project's terms of reference state that public interfaces are maintained in
Python only. Numerical correctness, scientific benchmarks, and DESC use are
explicit priorities. The documentation also describes an aspiration for monthly
bug-fix releases and nearly immediate critical fixes.

The repository implements native libraries, headers, pkg-config metadata, and
native tests, but a stable public C interface is not promised by the cited terms.
Standalone C installation should therefore not be assumed to be a required
maintained public product.

Existing native installation behavior should not disappear accidentally.
Whether to continue supporting it is a separate decision. Native numerical
tests remain useful even if Python is the only public product.

The Python/C interface guide also describes a growing Python implementation
and declining reliance on C. That direction is relevant to future build and
binding choices; it does not mean the current native requirements have
already disappeared.

References: `readthedocs/source/terms.rst:17-27,51-65` and
`readthedocs/source/understanding_the_python_c_interface.rst:7-18,245-248`.

No project `GLOSSARY.md`, `AGENTS.md`, or `docs/adr/` was found during this
review. No documented architecture-decision conflict was identified; this does
not establish that there are no other project constraints.

### 2.3 Terms used here

These terms describe different responsibilities, not competing replacements
for the same task.

| Term | Meaning in this review | Examples |
| --- | --- | --- |
| Development environment | The interpreter, packages, compiler tools, native libraries, and activation settings used to develop and test CCL. | Conda, Pixi, venv plus system packages |
| Native build-system generator | Configures the native build, finds dependencies, and generates rules for binding generation, compilation, linking, and installation. It does not itself execute the compiler commands. | CMake, Meson |
| CMake generator | Selects the format of the build rules CMake produces during configuration. | `Unix Makefiles`, `Ninja` |
| Build executor | Reads and executes the generated rules, invoking SWIG, compilers, linkers, and other tools as required. | Make, Ninja |
| Python build frontend | Invokes the package's Python build backend to create distributions. Some frontends also install the resulting wheels. | pip, uv, `python -m build` |
| Python build backend | Implements Python packaging operations, including metadata generation and building wheels, source distributions, and editable wheels. | setuptools, scikit-build-core, meson-python |
| Binding technology | Connects Python code to native functions and objects. | SWIG, Cython, CFFI, pybind11, nanobind |
| Wheel | A Python binary distribution that can contain Python files and compiled extensions. | A `pyccl` `.whl` file |
| Source distribution | A release source archive, usually called an sdist, from which a Python build frontend can ask the Python build backend to build a wheel. | `pyccl-3.3.6.tar.gz` |
| Feedstock | The external conda-forge repository containing a package's recipe, build scripts, patches, and build configuration. | `conda-forge/pyccl-feedstock` |
| ABI | Binary compatibility requirements, including function calling conventions and data layouts. | CPython, NumPy, CCL, and native-library compatibility |

In CCL, the **native build** compiles C source code and SWIG-generated C
binding code, then links the compiled code into libraries and the Python
extension `pyccl/_ccllib.so`. A C source or header change requires recompiling
the affected code and relinking the outputs before Python can use that change.
A SWIG `.i` file change requires regenerating the binding code and compiling
it. Neither happens merely because a Python file is imported. The developer
command that performs these steps is given in Section 3.2.

For example, adopting Pixi does not replace CMake. Adopting scikit-build-core
does not replace SWIG. Using Conda for development does not require
conda-forge-only distribution.

For a source installation, pip invokes the Python build backend to build a
wheel, then installs that wheel. When installing an existing wheel, pip does
not need to invoke the build backend. `python -m build` creates distributions;
it does not install them into the user's environment.

## 3. Current Build And Test Workflows

The following are **workflows: ordered actions performed during installation,
testing, or release**. They are not dependency graphs. Separate workflows are
shown separately because they build and verify different things.

### 3.1 Shared Python/native build procedure

CCL's own Python packaging workflows currently share custom code in
`setup.py`:

1. A Python build frontend invokes setuptools, CCL's Python build backend.
2. Setuptools runs CCL's custom `build_py` command, which builds the C library and Python extension.
3. If `build/CMakeCache.txt` exists, the custom code removes the entire fixed `build/` directory.
4. The code runs CMake to configure the build and generate build rules in `build/`.
5. The code runs `make -Cbuild _ccllib`. Make executes the generated rules, invoking SWIG, the C compiler, and the linker to produce the Python extension and its required C libraries.
6. The compiled extension `_ccllib.so` and generated Python binding file `ccllib.py` are copied into `pyccl/` in the checkout.
7. Setuptools uses that source package to prepare the Python distribution; for an installation, pip then installs the resulting wheel.

**CMake configuration and generator selection:** `setup.py` constructs this
command; the angle-bracket values below are placeholders, not literal arguments:

```text
cmake -H. -Bbuild \
  -DPYTHON_VERSION=<build interpreter's version> \
  -DPYTHON_EXECUTABLE=<build interpreter's executable>
```

`-H.` identifies the source directory and `-Bbuild` identifies the directory
for generated build files. These are older spellings of the usual
`-S . -B build` form. The Python values come from the interpreter running the
Python build backend, potentially inside pip's isolated build environment.

No `-G` option is passed. CMake therefore uses its default generator, unless
the `CMAKE_GENERATOR` environment variable selects another. The inspected
local `build/CMakeCache.txt` records **`Unix Makefiles`**, which produces
Makefiles in `build/`. This is observed local selection, not an explicit
project setting guaranteeing the same generator in every environment.

**Build execution:** after CMake finishes configuration and generation,
`setup.py` runs:

```bash
make -Cbuild _ccllib
```

`-Cbuild` tells Make to read the generated Makefiles in `build/`; `_ccllib`
selects the Python-extension target and its dependencies. Make then runs the
required binding-generation, compilation, and linking commands. CMake's
generation of Makefiles and SWIG's generation of C/Python bindings are separate
operations performed by different tools at different stages.

The current workflow **requires Make-compatible generated rules** because
`setup.py` hard-codes Make. Selecting the `Ninja` generator would produce Ninja
files, but the subsequent Make invocation would not execute them. Installing
Ninja alone does not make this workflow use it. Section 5.2 recommends repairing
this generator/executor mismatch risk; that repair is not current behavior.

There is also a legacy custom `develop` command. It should not be confused with
the supported modern editable-install behavior.

This procedure mixes native compilation, build-directory cleanup, source-tree
modification, and Python packaging. Its problems affect developer installs,
CI, and release builds.

References: `setup.py:12-40,58-77`, `pyproject.toml:1-3,45-48`, and
`pyccl/CMakeLists.txt:24-40`.

### 3.2 Developer workflow

The documented development path is:

1. Create a Conda environment from `.github/environment.yml` and activate it.
2. From the repository root, run `pip install -v -e .` to create an editable CCL installation and compile its C library and Python extension.
3. Develop against the checkout and run Python tests.
4. After changing C source, C headers, or SWIG `.i` files, run `pip install -v -e .` again from the repository root, with the development environment still active.
5. Restart any running Python process that has imported CCL, then run the relevant tests to check the rebuilt code.

**Exact recompilation command:**

```bash
pip install -v -e .
```

The `.` refers to the repository root. This is the same command as the initial
editable installation, not a separate command that the developer must invent.
It invokes both stages in Section 3.1 automatically: first CMake configures the
build and generates its build rules, then Make executes those rules to generate
SWIG bindings, compile and link the C library and Python extension, and finally
the custom packaging code copies the outputs into the checkout. Developers do
not run a separate CMake configuration command for this documented Python
development workflow. Its existing local build uses `Unix Makefiles`; the
packaging code assumes Make-compatible rules rather than explicitly selecting
that generator.

| Files changed | Required developer action |
| --- | --- |
| Ordinary Python `.py` files | No C compilation or CCL reinstallation is needed. Run a fresh Python process to avoid using already-imported old Python code. |
| C source `.c` files or C headers `.h` used by CCL | Run `pip install -v -e .` to recompile and relink, then restart Python and test. |
| SWIG binding input `.i` files, including embedded C helpers | Run `pip install -v -e .` to regenerate the bindings, compile and relink, then restart Python and test. |
| A branch switch that changes C source, headers, or SWIG inputs | Run the same recompilation command before testing the new branch. |

Editable installation makes ordinary Python source changes available without
reinstalling CCL. It does **not** automatically recompile changed C code or
regenerate changed SWIG bindings on import. Running `pytest` alone does not
perform that recompilation. Rebuilding also does not replace an extension
already loaded into a running interpreter or notebook; restart that process
or notebook kernel.

The documentation also gives `pip install --no-deps -e .` for an environment
whose runtime dependencies are already supplied. It invokes the same CCL
rebuild while skipping runtime dependency installation; `--no-deps` does not
disable Python build isolation.

The editable-build failure-handling risk in Section 5.2 still applies: check
the build output for warnings or compilation failures rather than treating a
successful pip exit as proof that the changed C code was rebuilt correctly.

The inspected developer workspace also contains a separate `build-c-tests/`
directory. It provides an existing native build/test tree, but is untracked and
was not treated as the project's canonical developer workflow. The untracked
root `environment.yml` likewise records local work rather than a settled
project configuration.

Legacy debugging instructions remain in the documentation and depend on
deprecated setup/pip options.

References: `CONTRIBUTING.md:23-43` and
`readthedocs/source/developer_installation.rst:7-66,123-124`.

### 3.3 Pull-request and branch CI workflow

The CI configuration creates jobs for five Python labels on Linux and macOS.
Each build/test job follows this general sequence:

1. Select a Python version and create or restore a Conda environment.
2. Update/install the scientific environment, including optional integrations.
3. Perform optional-package workarounds and checks, including forced ISiTGR rebuilding.
4. Install CCL and compile its C library and Python extension with `pip install -v -e .`.
5. Run `cmake -H. -Bbuild -DPYTHON_VERSION=0.0.0` to reconfigure and regenerate the build rules, then `make -Cbuild all` to execute them and build the additional C library/test targets. This step also assumes Make-compatible generated rules.
6. Run native tests, Python tests, and scientific benchmarks; collect coverage.

Linting runs separately.

This is primarily validation of an **editable checkout**. It is not ordinary
installed-wheel validation. Installing GSL and FFTW from Conda also means that
these jobs do not establish that CCL's native-library download/build fallbacks
work.

The extra `make -Cbuild all` command is for the C library/test targets beyond
the Python extension build. It is not a replacement for the developer's
`pip install -v -e .` command, which also copies the rebuilt extension into
the Python package. In the observed Ubuntu jobs, the extra compilation step
took only 1-3 seconds; it was not necessarily another full CCL rebuild.

Reference: `.github/workflows/ci.yml:47-153`.

### 3.4 CCL's PyPI release workflow

Wheel production and source-distribution production are separate jobs:

**Wheel jobs, independently for Linux and macOS:**

1. Invoke cibuildwheel on the checkout.
2. Each configured wheel build invokes CCL's Python/native build procedure described in Section 3.1.
3. Portable-wheel tooling handles external-library packaging and linkage repair.
4. The configured wheel test imports `pyccl` and prints its version.

**Separate source-distribution job:** create the sdist on Linux. This job is
not the next step after wheel testing; it is an independent build.

**Publication:** after the required build jobs complete, collect their outputs
and publish them to PyPI using trusted publishing.

The current wheel configuration covers Linux x86_64 and macOS arm64.

The workflow does not rebuild the exact separately produced sdist into the
released wheels. Its configured wheel checks are substantially narrower than
the checkout's numerical tests, and the release jobs do not depend on a core
numerical-acceptance job.

The wheel import check uses cibuildwheel's normal installed-wheel mechanism.
The checkout-import problem described below for the local Makefile must not be
attributed to cibuildwheel.

References: `.github/workflows/publish.yml:9-111` and
`pyproject.toml:50-61`.

### 3.5 Local package-validation workflow

`make test-build` performs this sequence:

1. Upgrade packaging tools in the active environment.
2. Run `python -m build` to create an sdist and wheel.
3. Check metadata with Twine.
4. Create a fresh venv and install the wheel.
5. Import CCL from a command launched in the repository root.
6. Delete the generated outputs.

The standard `python -m build` behavior normally builds the wheel from the
sdist. That is useful and should be preserved.

The import location is the problem: Python can select files from the checkout
instead of the newly installed wheel. A fresh venv alone does not prevent this.
Upgrading tools in the active environment and deleting diagnostic outputs also
make this a less isolated validation procedure than its name suggests.

Reference: `Makefile:5-31`.

### 3.6 conda-forge release build

The separate `conda-forge/pyccl-feedstock` repository defines how conda-forge
builds and publishes CCL packages. Its recipe and build script use a different
native-build procedure from CCL's own `setup.py`:

1. Download and checksum the released PyPI sdist.
2. Apply a patch that disables CCL's setuptools configure/build calls.
3. Supply conda-forge native libraries, compilers, and OpenMP packages.
4. Run CMake to configure and generate build rules, then `make _ccllib` to execute those rules, using feedstock-specific settings rather than CCL's custom `setup.py` build calls.
5. Install the Python package using pip without allowing CCL's custom `setup.py` code to replace that build.
6. Run the recipe's declared package checks and publish Conda packages.

The build script also forces OpenMP, supplies a compiler-warning flag, and
temporarily exposes SWIG in the host prefix.

This is important evidence of duplicated build responsibility: the feedstock
works around CCL's own packaging procedure rather than simply using it.

The current schema-1 recipe explicitly declares a Python import check and
disables `pip_check`. A numerical `run_test.py` exists but is not referenced by
that recipe; its execution was not established.

References: the pinned feedstock recipe, build script, patch, and configuration
listed under [D1]-[D3] in Section 12.

### 3.7 Documentation build

Read the Docs configuration and requirements were inspected. No separate
documentation-build failure was reproduced, and this review identifies no
specific problem with that workflow.

### 3.8 What each workflow actually verifies

| Workflow | Main subject of validation | Important limitation |
| --- | --- | --- |
| Developer editable install | Working checkout plus rebuilt extension | Existing or stale generated files can influence success. |
| PR/branch CI | Broad scientific correctness of an editable checkout | Optional setup can prevent CCL testing; requested Python may change during solving. |
| CCL's PyPI release wheels | Repaired installed-wheel import and reported version | No configured numerical or packaged-data acceptance test. |
| Local `make test-build` | Source/wheel build, metadata check, installation commands | Import can resolve to the checkout, not the installed wheel. |
| conda-forge package build | Native Conda package and runtime dependency metadata | Separate patch/build procedure; declared checks do not establish full scientific correctness. |

## 4. Evidence From Existing Builds And Tests

This section records observations from selected CI runs, the active developer
environment, and local checks. CI results apply to the linked revisions; local
checks used existing compiled artifacts rather than a clean rebuild.

### 4.1 Actual CI runs

| Run | Revision | Observed result |
| --- | --- | --- |
| [6 November fix PR](https://github.com/LSSTDESC/CCL/actions/runs/42245476425) | Head `bcbe8738` | Five Ubuntu build jobs passed; five macOS build jobs failed before CCL installation; lint passed. |
| [27 October master](https://github.com/LSSTDESC/CCL/actions/runs/40494979894) | `9e9d1dca` | All ten build jobs and lint passed. |
| [28 July PyPI publication](https://github.com/LSSTDESC/CCL/actions/runs/30345307985) | `v3.3.6`, `66b05e1a` | Sdist, Linux wheels, macOS wheels, and publication succeeded. Detailed wheel logs were unavailable with HTTP 410. |

In the [6 November Ubuntu job labelled Python 3.14](https://github.com/LSSTDESC/CCL/actions/runs/42245476425/job/127986447605):

- Python 3.14.10 was initially selected.
- Environment solving replaced it with Python 3.12.16.
- The job passed 11 native tests, 932 Python tests, and 441 benchmarks.
- GSL 2.8 and FFTW were selected from the Conda prefix, not source-build fallbacks.

A green matrix job labelled 3.14 therefore did not prove Python 3.14
compatibility. The inspected macOS jobs labelled 3.13 and 3.14 also invoked
Python 3.12 during their setup.

The 6 November macOS failures were:

- Python label 3.10: optional `classy` compilation failed in Xcode SDK C++ headers.
- Python labels 3.11-3.14: ISiTGR compilation/installation succeeded, but its import check failed with duplicate `LC_RPATH` entries for the Conda library directory.

None of those five jobs reached CCL installation, compilation, unit tests, or
benchmarks. They do not demonstrate a CCL compiler or numerical-test failure.

### 4.2 CI timing and caching

Observed 6 November Ubuntu step ranges:

| Step | Duration |
| --- | --- |
| Scientific environment installation | 113-172 seconds |
| Editable CCL installation | 13-20 seconds |
| Additional native compilation | 1-3 seconds |
| Python-test step | 96-187 seconds |
| Benchmark step | 168-313 seconds |

The inspected Ubuntu job's numerical output reported 94.14 seconds for the
932 Python tests and 165.76 seconds for the 441 benchmarks. Those output timings
and the broader workflow-step timings measure different amounts of work.

Cache observations:

- The pip cache is restored after environment installation, so it cannot accelerate that earlier Conda/pip installation step.
- In the inspected 6 November macOS 3.11 job, environment setup built CLASS and ISiTGR before a roughly 192 MB pip cache was restored. ISiTGR was then rebuilt again.
- The 27 October run showed useful Conda environment reuse: all five macOS environment-install steps were skipped after restoration.
- Forced ISiTGR rebuilding still took 33-69 seconds per macOS job in that successful run.

The observed 28 July release took 12 minutes 37 seconds for Linux wheel
production and 16 minutes 19 seconds for macOS wheel production. Successful
historical publication does not establish the contents or scientific validation
of current-branch wheels.

### 4.3 Active developer environment

| Item | Observed state | Meaning |
| --- | --- | --- |
| Environment | Conda `ccl-dev` | A real active developer environment was inspected. |
| Python | 3.12.16 | Installed editable metadata points to this checkout. |
| setuptools | 84.2.1 | Its editable-build failure behavior was examined separately. |
| setuptools-scm | 9.2.2 | Consistent with the current `<10` constraint. |
| CMake / SWIG | 4.4.5 / 4.5.1 | These are local tools, not declared support guarantees. |
| NumPy / SciPy | 2.2.6 / 1.18.1 | Both inspected environment specifications requested SciPy `<1.14`. |
| Compiler / OpenMP | Conda Clang and OpenMP | Activation does not establish native-library selection. |
| GSL / FFTW actually linked | Homebrew GSL 2.8 and FFTW 3.3.11 | Conda also had GSL/FFTW installed; mixed library origins were confirmed. |

`otool -L pyccl/_ccllib.so` showed additional float and long-double FFTW
libraries. CCL's inspected FFTW calls use double precision; the discovery code
adds those optional libraries when found.

The existing CMake caches differ:

- `build/` records the `Unix Makefiles` generator, Python 3.12.16, and a SWIG executable from a temporary pip build-isolation environment.
- `build-c-tests/` records a Python selector of 0.0.0 and Conda SWIG.

These records are useful evidence of different build inputs. They are not proof
that either existing build is broken. The fixed directory used by editable
setup still ignores caller-selected build-directory choices.

### 4.4 Local checks performed

The investigation used existing compiled files; it did not rebuild the project.

- Importing CCL and calculating a native-backed cosmology distance succeeded. The returned comoving radial distance at scale factor 0.5 was 3421.2358448.
- The existing native executable passed all 11 tests when run from outside the checkout.
- The same executable, given a nonexistent test filter, ran zero tests and returned success.
- A public distance calculation accepted scalar, list, float32, strided-array, and read-only-array inputs. It returned a scalar float or a float64 array with the appropriate shape.

Representative Python tests:

| Test files | Result |
| --- | --- |
| `test_background.py`, `test_pyutils.py` | 151 passed |
| `test_pk2d.py`, `test_tk3d.py`, `test_tracers.py`, `test_cosmology.py`, `test_cosmology_parameters.py` | 104 passed; one RuntimeWarning for an invalid square root in a power-operation test |
| `test_swig_interface.py`, `test_fftlog.py` | 19 passed |
| Total | 274 passed |

These checks establish a partial baseline. They do not establish clean-build
correctness, full benchmark compatibility, complete native-memory safety, or
the correctness of any proposed replacement tool.

### 4.5 Checks not performed

- A clean CCL rebuild.
- A fresh installed-wheel numerical/data test outside the source tree.
- A source-download dependency-fallback build.
- The complete local Python-test and benchmark suites.
- An installed C library/header/pkg-config test using a fresh prefix.
- A trial build using a different environment manager, Python build backend, native build-system generator, or binding technology.
- A binary-content or license-compliance audit.

## 5. Problems In The Current Implementation

### 5.1 Environment selection does not guarantee the requested interpreter or libraries

**Recommendation strength: strong.**

The CI downgrade and the developer's mixed native-library origins demonstrate
that environment declarations do not reliably describe what gets tested.
The current full scientific environment can also fail before any core CCL
validation occurs.

Recommended changes:

- Constrain Python during solving and verify its version after environment updates.
- Record the selected compiler and actual GSL/FFTW/OpenMP locations.
- Define a minimal CCL build/test environment separately from optional integration environments.
- Keep optional integration coverage, but report its failures independently of core CCL results.
- Declare ownership of packages installed with Conda versus pip, and pin VCS dependencies deliberately.
- Restore caches before the work they should accelerate; key them for the actual environment and architecture.

The benefit is consistent setup and independently useful CI results. Merely
moving all declarations into another file or another manager would not address
the demonstrated problems.

Verify clean and cached setups, interpreter identity, native linkage, and that
optional setup failure does not suppress core results.

References: `.github/environment.yml:5-34`, `.github/workflows/ci.yml:47-149`,
`CONTRIBUTING.md:23-43`, and the CI/local evidence in Section 4.

### 5.2 Custom Python packaging code owns too many unrelated actions

**Recommendation strength: strong.**

Specific problems in `setup.py`:

- Deletes the entire shared `build/` directory (`:15-16`).
- Does not explicitly select a CMake generator, but hard-codes Make for execution (`:19-21,29`). Selecting Ninja would leave the execution command incompatible with the generated files.
- Assumes `_ccllib.so` naming and manually copies generated outputs into the checkout.
- Does not check the native copy command's exit status (`:34`).
- Performs native compilation in custom `build_py` (`:62`) and retains a legacy `develop` path.

There is also a concrete tool-behavior concern. Installed setuptools 84.2.1
catches failures from custom `build_py` during editable installation. An
in-memory simulated compiler exception returned `None` and a warning rather
than propagating the exception. This was a simulation of setuptools behavior,
not a reproduced failing CCL compilation.

An editable installation can consequently appear successful when native work
failed; stale generated files increase that risk. Ordinary wheel failure
handling is different.

Recommended changes:

- Use maintained native Python packaging support, or a minimal supported `build_ext` implementation.
- Give different interpreter/configuration builds separate persistent directories.
- Select and record the CMake generator deliberately. Replace hard-coded `make -Cbuild _ccllib` with `cmake --build build --target _ccllib`, which invokes the executor for the configured generator. This is a proposed implementation change, not a replacement developer command supported by the current packaging workflow; packaging must still copy or install the extension and generated Python binding file.
- Install generated outputs into the intended package location rather than depending on source-tree copies.
- Propagate all configure, compile, and copy failures.
- Support incremental C compilation and relinking after source/header changes, binding regeneration after SWIG `.i` changes, and debugging without deleting unrelated build work.

Verify clean/editable/wheel builds and the documented developer command
`pip install -v -e .` after C source, header, and SWIG `.i` changes. Also verify
repeated builds with no source changes, Debug configuration, multiple
interpreter identities, and compiler failure both with and without old
generated files present. These checks must test the rebuilt extension in a
fresh Python process.

References: `setup.py:12-40,58-77`, `pyccl/CMakeLists.txt:24-40`, and the inspected
setuptools `command/editable_wheel.py:296-330`.

### 5.3 Installed packages receive weaker checks than the checkout

**Recommendation strength: strong.**

The checkout receives broad scientific testing. The release wheel receives an
import/version check. The local wheel check can import the checkout. The
conda-forge recipe's declared checks are likewise narrow.

Recommended changes:

- Reuse one installed-package verification procedure locally, in CI, and before publication.
- Run it outside both the checkout and build directories and assert where CCL was imported from.
- Execute a native-backed cosmology calculation and load packaged CosmicEmu data.
- Verify metadata, native dependency availability, and intended package contents.
- Build and test a wheel from the exact sdist intended for publication.
- Retain the existing broad editable scientific suite; an installed-package smoke test supplements rather than replaces it.

The local `python -m build` source-to-wheel behavior is already useful. The
required correction is isolation and actual installed-package verification,
not a claim that it currently skips the sdist.

References: `Makefile:5-31`, `MANIFEST.in:1-16`, `pyproject.toml:45-61`, and both
GitHub workflow files.

### 5.4 Native dependency selection and linkage are scattered

**Recommendation strength: strong.**

GSL and FFTW can be discovered as installed libraries or built from source.
Their include paths, library directories, library lists, and build-order
requirements are expressed through loose variables and repeated target logic.

Consequences and evidence:

- Global include/link/compiler settings make it difficult to see which output requires which dependency.
- Shared `ccl` and Python's static `ccl_static` express different linkage requirements. The latter omits explicit OpenMP propagation used for shared CCL; some global Release flags can conceal this difference.
- Existing developer linkage uses Homebrew libraries despite Conda installations.
- Optional FFTW float/long-double libraries are linked when discovered although the inspected numerical calls use double precision.
- Fallback dependencies install into `build/extern`, while installed CCL headers/pkg-config require GSL/FFTW development inputs that are not carried into the CCL install prefix.
- Historical commit `1114eaf2` fixed FFTW download verification using the GSL hash instead of the FFTW hash.
- Fallback archives use old pinned versions and MD5 verification over HTTP/FTP.

The fallback-install issue means an installed CCL prefix alone does not satisfy
the native development requirements when the original machine lacked those
dependencies. Other-configuration linkage/PIC failures were not reproduced.

Recommended changes:

- Express dependency requirements on the CMake targets that use them.
- Centralize installed-versus-source-built selection, version requirements, and build ordering.
- Make selected library origins explicit.
- Reconcile source-built dependency locations with native installation requirements.
- Modernize transport and digests within the existing source-build process.
- Retain both dependency acquisition modes unless supported source-build policy is deliberately narrowed.

Existing installed headers expose GSL types; simply marking all GSL requirements
private would misrepresent those headers. Conversely, Python-only public
support may justify reconsidering standalone C installation separately.

Verify installed and fallback dependencies, shared and Python-static outputs,
OpenMP behavior, and a small installed C consumer using pkg-config if native
installation remains supported.

References: `cmake/Modules/BuildGSL.cmake:3-25`, `BuildFFTW.cmake:3-23`,
`FindFFTW.cmake:117-128`, `CMakeLists.txt:60-103,115-139`, and
`pyccl/CMakeLists.txt:12-21`.

### 5.5 Native configuration and tests are not independently convenient

**Recommendation strength: worth exploring; lower priority than the above.**

Problems:

- The native configuration always processes the Python subdirectory and discovers Python, NumPy, and SWIG. `EXCLUDE_FROM_ALL` excludes default building, not configuration.
- The NumPy finder records failure but continues parsing missing/invalid output.
- The declared CMake minimum is 3.5, while Linux uses `target_link_options`, introduced in 3.13.
- The native test executable is always built/installed but is not registered with CMake's test runner.
- The native test runner can report success after discovering zero tests.

Recommended changes:

- Make Python binding discovery optional when only native work is requested.
- Align the declared CMake requirement with commands actually used.
- Register native tests and reject accidental zero-test success.
- Select test/development installation content deliberately.
- Verify native configuration, Debug/Release builds, external build directories, and installed behavior where supported.

Ordinary top-level out-of-source builds already work. Nested inclusion is not
established as a supported use case and should not be added simply because the
existing CMake files could be made more general.

The current full native runs did execute all 11 tests. The zero-test probe is a
runner weakness, not evidence that those full runs were empty.

References: `CMakeLists.txt:1,72-76,105-139,151-152`,
`pyccl/CMakeLists.txt:4-10`, `cmake/Modules/FindNumPy.cmake:48-71`, and
`benchmarks/ctest.h:539-603`.

## 6. Development Environment Choices

### 6.1 Is Conda justified?

**Yes as a supported reference environment; no as an unavoidable CCL requirement.**

Conda provides cross-language packages, native libraries, compilers and
activation settings as well as Python. That is useful for CCL's native build
and especially its optional C++/Fortran scientific integrations.

The Conda ecosystem, the `conda` executable, and conda-forge are not synonymous.
Miniforge provides Conda/mamba configured for conda-forge. Pixi can consume the
same ecosystem without requiring the Conda CLI.

Compiler activation matters: compiler implementation packages and activation
packages have different roles. Installing GSL/FFTW/Python and modifying `PATH`
does not establish which compiler or libraries CMake uses. The observed local
Homebrew linkage is an example.

The oversized, mutable, mixed environment is the current problem. Conda itself
is neither proof of reproducibility nor a demonstrated cause of every failure.

### 6.2 Alternatives and incremental improvements

| Option | Useful capability | CCL-specific limitation | Assessment |
| --- | --- | --- | --- |
| Miniforge + Conda/mamba | Native and Python packages, compiler activation, familiar workflow | Still needs constrained Python, deliberate discovery, package ownership, and smaller integration environments | Lowest-disruption reference environment |
| Conda locks / conda-lock | Preserve resolved packages for each platform rather than repeating unconstrained solves | Mixed pip support and installer/lock formats need verification | Incremental improvement without changing all tools |
| Pixi | Workspace manifest, platform locks, tasks, activation, named environments and features | Still uses Conda packages; Conda and PyPI solving is sequential, not one global solve | Worth evaluating for contributor setup |
| uv + venv + native system/site packages | Python versions, dependency resolution, installation, lock/sync workflows | Compiler, GSL/FFTW headers, OpenMP, SDK and native discovery come from elsewhere | Good when the native stack is already managed |
| Nox or tox | Repeatable build/test/lint sessions and Python environments | Not native provisioning or a Python build backend | Useful only if duplicated commands disappear |
| Reference container | Captures Linux tools/userland for reproduction and installed-package checks | Does not replace host macOS testing; adds image/input/security maintenance | Optional reference, not default contributor requirement |

The researched Conda documentation states that version 26.5+ can read
`conda-lock.yaml` and `pixi.lock`. A new environment manager is therefore not
needed solely to obtain resolved locks. The conda-lock pip documentation calls
mixed support experimental; format/installer behavior must be verified for
CCL's actual dependencies.

Pixi's environment/task functionality is separate from its preview
package-building functionality. Evaluating its contributor workflow does not
require adopting another package build system.

Nox and tox should not be added on top of Pixi tasks and Makefile commands for
the same behavior. Nox has documented use in packaging/scientific projects
including cibuildwheel and pybind11, but adoption elsewhere is not proof of a
CCL benefit.

### 6.3 Mixed Conda/pip environments and build isolation

Use explicit ownership rather than assuming mixing is always broken:

- Declare which tool owns Python, NumPy/SciPy, compilers, GSL/FFTW, and each integration.
- Install Conda packages first, then pip-only requirements; avoid pip `--user` inside the project environment.
- Prefer recreation to unrecorded Conda changes after pip has replaced packages.
- Pin Git dependencies deliberately and retain readable specifications as well as locks.

With Python build isolation enabled, the Python build frontend installs the
declared build-time Python distributions into a separate build environment and
runs the Python build backend there. Some distributions contain executables
such as CMake or SWIG. Build isolation does not infer
all native prerequisites, create an operating-system sandbox, or prevent
discovery of host libraries.

It can also select build-time NumPy/setuptools/tools that differ from the
runtime environment. Using `--no-build-isolation` can make that selection
intentional, but transfers responsibility for provisioning all build
requirements to the caller and can conceal undeclared requirements.

Keep these separate:

| Level | What it establishes |
| --- | --- |
| Readable dependency specification | Desired constraints; a new solve can select different packages |
| Resolved platform lock | Particular packages selected for each platform |
| Consistent developer/CI setup | Same selection plus activation, native discovery, configuration, and rebuild procedure |
| Fully controlled build inputs | Also controls host discovery and build-script downloads |
| Reproducible binary output | Requires separate evidence about toolchains, flags, paths, timestamps, and other compilation inputs |

A lock does not guarantee successful compilation, numerical equivalence,
bit-for-bit reproducibility, or freedom from defects in dependency packages. A container base
digest likewise does not freeze later package downloads.

Sources: [E1]-[E10].

## 7. Native Build And Python Packaging Choices

### 7.1 Is CMake justified?

**Yes for the behavior already implemented.** CMake is the native
build-system generator, not the tool executing compiler commands. Its
configuration finds dependencies and defines rules for OpenMP,
platform/compiler linking, SWIG generation, shared/static outputs, and tests.
Make currently executes the generated rules. One `objlib` compilation already
feeds multiple native outputs; that reuse should be preserved.

The review does not recommend replacing CMake merely because the current
Python installation code is complex. That code is largely project-maintained
orchestration around CMake.

Modernize target-specific requirements, tool-version declarations,
Python/NumPy discovery, optional binding/test configuration, and installation
selection. If standalone C installation is not a product, avoid including its
headers/pkg-config/test executables in Python package installations; do not
discard native tests.

### 7.2 Build alternatives

| Choice | Main benefit | Work still required | Assessment |
| --- | --- | --- | --- |
| Modern CMake + scikit-build-core | Keep the native implementation; replace custom Python build orchestration | Correct installation outputs, package/source contents, editable behavior, feedstock integration | Preferred candidate for simplification |
| CMake + supported setuptools `build_ext` | Smallest interim repair of the unsupported build path | Custom configure/build/output mapping and failure handling remain | Viable if Python build backend migration is deferred |
| Meson + meson-python | Established scientific build tooling; concise declarations and documented native editable rebuilds | Port the native build, dependency acquisition, SWIG rules, platform handling, tests, install rules and feedstock | Credible, but a larger migration |
| Direct setuptools `Extension` | Can compile C and SWIG sources without a separate native build language | Native discovery/fallbacks, OpenMP, platform behavior and standalone native support must be replaced or reduced | Attractive only after deliberately narrowing requirements |
| Ninja / compiler cache | Faster rule execution or reused compilation | Does not solve package ownership, environment drift or native discovery | Tactical optimization; measure first |
| Bazel, Nix/Spack, Conan/vcpkg | Solve other large build/provisioning requirements | Introduce additional configuration/maintenance responsibilities | No demonstrated net gain for the current problem |

Meson can retain SWIG through generated-source rules; adopting it does not
require a binding rewrite. Its dependency fallbacks need suitable build
definitions; the existing external-library recipes do not automatically become
simpler. SciPy and NumPy establish real scientific adoption, not automatic CCL
suitability.

Keeping equivalent direct-setuptools and CMake-generated compilation rules would
create two implementations to maintain. Removing CMake is reasonable only if
the project intentionally removes or replaces the responsibilities it performs.

Sources: [B1]-[B11].

### 7.3 Would scikit-build be useful or extra complication?

**scikit-build-core has a credible benefit if it replaces code rather than
wrapping the existing custom procedure.**

Classic scikit-build historically integrates setuptools and CMake. Core's
Python build backend replaces setuptools while retaining CMake to configure
and generate native build rules and a Make/Ninja executor to run them. The
latest classic documentation examined
describes a 1.0 compatibility transition and recommends core directly without a
setuptools-specific need; that documentation identified an RC/development
version, not a verified stable-release policy.

No concrete setuptools-only plugin requirement was found in CCL. Core directly
is therefore the stronger candidate. SimpleITK's current first-party
configuration uses core, SWIG, setuptools-scm, and selected Python installation
content, demonstrating a relevant combination.

| Concern | Core's contribution | CCL's remaining responsibility |
| --- | --- | --- |
| Configure/build/package | Invokes CMake configuration/generation and execution of the generated build rules; manages build directories and installation staging | Correct targets and install rules; deliberate, recorded generator selection |
| SWIG outputs | Documented SWIG integration and Python install locations | Include both compiled `_ccllib` and generated `ccllib.py`, all Python files and CosmicEmu data |
| Version/source release | setuptools-scm metadata provider and version passed to CMake | Preserve the current constraint; rebuild an sdist without Git metadata; translate setuptools-specific content settings |
| C/SWIG changes during editable development | Editable support and persistent build directories | Document and test the replacement for the current `pip install -v -e .` rebuild procedure; use fresh Python processes |
| Native dependencies/wheels | Uses existing CMake behavior | GSL/FFTW/OpenMP, SDK/compiler selection, fallback policy, repair, licensing and tests |
| conda-forge | A standard CCL package-build procedure that the recipe could invoke rather than replacing it with its own native build | Coordinate recipe changes and retire the patch/external replacement build where possible |

Important qualifications:

- It is not a one-line Python build backend change. Current native install rules do not correctly describe all Python package outputs.
- `MANIFEST.in` and setuptools package-data settings no longer govern core's native packaging. Reproduce their intended contents explicitly.
- The existing feedstock patch will not survive a Python build backend switch unchanged.
- Core's automatic recompilation of changed C code when the package is imported is explicitly experimental in the stable documentation examined. It is not CCL's current behavior. A migration should provide a documented, tested manual rebuild command without relying on automatic recompilation.
- Recompiling C code or regenerating SWIG bindings during editable development needs persistent build tools/headers and typically deliberate no-isolation setup with these alternative backends.
- Recompilation does not refresh an already loaded `pyccl/_ccllib.so`; restart the Python process or notebook kernel before testing.
- meson-python documents automatic rebuilding on first import in a new Python process when build inputs have changed, but also needs live native build dependencies. This is an alternative-backend capability, not CCL's current rebuild procedure.
- Meson editable data locations can require resource-aware access. CosmicEmu derives data paths from `__file__`; test that behavior rather than assuming the Python build backend handles it.

A successful migration should remove or substantially reduce custom `Build` and
`Develop` commands, manual configure/Make/copy calls, binary package-data special
cases, and conda-forge build workarounds. If those remain, core may be extra machinery
with little gain.

Adding one maintained dependency can still reduce the amount of code the
project must maintain. Dependency count alone is not a useful measure of
simplicity.

Sources: [B1]-[B4], [B10]-[B11], and [D1]-[D3].

## 8. Distribution Choices

### 8.1 Existing published coverage

As of 6 November 2026, `pyccl` 3.3.6 was available on both PyPI and conda-forge.

| Distribution | Observed coverage | Qualification |
| --- | --- | --- |
| PyPI wheels | Ten wheels: CPython 3.10-3.14 for Linux x86_64 and macOS arm64 | Not every platform/interpreter receives a binary |
| PyPI source | `pyccl-3.3.6.tar.gz` | Also the feedstock's current source |
| conda-forge | Linux x86_64/aarch64 and macOS Intel/arm64 | Recipe variants and published availability are not scientific validation |

The current feedstock uses schema-1 recipes and rattler-build. It lists one
maintainer and automated update settings. Those facts matter if conda-forge
becomes the only supported binary distribution.

### 8.2 What Conda simplifies, and what remains

conda-forge supplies separately maintained native dependencies and runtime
constraints. CCL does not need to bundle those libraries into its own Conda
package simply to make installation work.

PyPI binary wheels instead need portable handling of native dependencies.
cibuildwheel's Linux/macOS repair defaults use auditwheel/delocate to adjust
linkage and, where needed, bundle shared libraries. CCL's build can also compile
fallback native dependencies statically. The precise native contents of the
published wheels were not inspected.

Moving to conda-forge-only binaries can remove CCL's own PyPI wheel-production,
repair, and wheel-specific verification work. It does not remove:

- CCL native compilation and Python packaging.
- Scientific tests and supported integration environments.
- Developer recompilation after C source/header or SWIG `.i` changes, using `pip install -v -e .` in the current workflow, and debugging.
- Feedstock build scripts, patches, platform/interpreter variants, compiler handling and native ABI migrations.
- Installed-package validation and reliable source/version handling.

The current feedstock also requires CAMB, FAST-PT, and matplotlib at runtime.
Conda-only does not automatically mean a smaller installed environment than
minimal PyPI CCL.

### 8.3 Policy alternatives

| Policy | Work removed | User/maintenance cost | When it fits |
| --- | --- | --- | --- |
| Conda plus PyPI wheels and sdist | No distribution retirement; using CCL's own build procedure for both channels can still remove duplicate build code | Maintain wheel matrices/repair/tests and a separate feedstock | Broad pip compatibility and easy binary installs matter |
| Conda binaries plus PyPI sdist | Retire CCL's own PyPI binary-wheel production and repair | Pip/uv users compile locally; source-build support/testing remains | Maintenance-first compromise that retains ordinary Python resolution |
| Conda binaries with sources elsewhere, no new PyPI releases | Retire all new PyPI publication and wheel jobs | Migrate feedstock source/update flow; pip cannot resolve new releases from PyPI | All intended users accept the Conda ecosystem |
| Source-only distribution | Minimize project-provided binaries | Native setup and diagnosis move onto users/sites; support cost can increase | An escape hatch for managed toolchains, not easy default installation |

**Conda binaries plus a PyPI sdist is a genuine intermediate option.** It is
not equivalent to preserving easy pip wheel installation. Users without native
tools/libraries would now have to acquire them and build CCL.

### 8.4 Source availability and release control

The feedstock currently downloads the PyPI sdist. Stopping only wheel uploads
preserves that source path. Stopping all new PyPI releases requires a replacement
source artifact and update-discovery configuration.

The replacement must be stable, versioned, checksummed, and buildable with the
correct version without Git metadata. A GitHub-generated tag archive must not
be assumed equivalent to the current sdist, especially with setuptools-scm.
Keep old published artifacts available for existing recipes and users.

The observed 3.3.6 release reached its first Conda upload about 5 hours 39 minutes
after PyPI publication. That is one release observation, not a delivery
guarantee. Sole reliance on the feedstock requires named maintenance coverage,
source/update ownership, and acceptable critical-release timing.

Source-download fallback policy is another independent choice. Conda-forge
supplies native libraries and SWIG, so exclusive supported Conda builds could
make fallbacks unnecessary. Retaining arbitrary source installs means either
maintaining fallbacks or requiring users to provide native prerequisites.

### 8.5 Projects that use CCL and licensing

Firecrown's inspected environment and installation documentation recommend
conda-forge CCL. That establishes a real Conda-oriented scientific use case, not
the fraction of all users willing to adopt Conda.

No reliable pip-versus-Conda user-share estimate was obtained. Distribution
retirement should not be justified by invented usage numbers. Pip does not
automatically fetch a missing dependency from conda-forge.

CCL labels its source BSD-3-Clause. GSL is GPL software, and GNU describes
distribution obligations for software using it. A specialist should review
actual linked/bundled distributions, metadata/notices, and source obligations
for both binary channels.

Separate Conda runtime packages or dynamic linking do not automatically remove
those obligations. This review does not assert a legal violation or a
channel-specific exemption.

Sources: [D1]-[D8], with native-setup qualifications in [E7].

## 9. SWIG And Binding Alternatives

### 9.1 What SWIG currently does

CCL has 18 tracked `.i` files, including a 2,970-line vendored `numpy.i`.
Generated `ccllib.py` and wrapper C are not tracked. These files contain native
helper implementation as well as declarations.

| Responsibility | Existing behavior | Why replacement is more than function declarations |
| --- | --- | --- |
| Input arrays | Convert sequences/dtypes, create contiguous storage as needed, validate dimensions, infer lengths, clean temporaries | Raw pointers do not reproduce accepted Python inputs |
| Output arrays | Allocate NumPy-owned arrays and pack multiple outputs/status | New bindings need correct shape, dtype, allocation and cleanup |
| Spline extraction | Copy native data before Python reshaping/axis restoration | Returning views changes mutation and post-destruction behavior |
| Vector helpers | Compiled loops, reused search objects, pointer tables, temporary splines | Many helpers are absent from `libccl`; scalar foreign calls do not replace them |
| Status/validation | Input/output status values and Python shape checks | C statuses do not automatically become Python exceptions |
| Parameters/globals | Live native struct proxies, mutation, reload/freeze behavior, snapshots | A copied dictionary is not a drop-in replacement |
| Native objects | Owned/borrowed pointers, separate allocation/free routines, context cleanup and pickle reconstruction | Incorrect automatic destruction can double-free or expose freed memory |
| Threading | Current ordinary generated calls retain the GIL; no project-specific callback/director machinery found | Different GIL defaults change concurrency requirements |

Representative references:

- `pyccl/numpy.i:225-269,752-770,2024-2050` for input conversion and output allocation.
- `pyccl/ccl_utils.i:95-181` and `pyccl/pyutils.py:689-744` for copied spline data.
- `pyccl/ccl_pk2d.i:50-64`, `ccl_tk3d.i:45-56`, `ccl_fftlog.i:30-60`, `ccl_covs.i:85-93`, and `ccl_core.i:17-33` for compiled helper behavior.
- `pyccl/ccl.i:33-34` and `pyccl/pyutils.py:66-93` for status/error handling.
- `pyccl/_core/parameters/parameters_base.py:63-141` for live parameter behavior.
- `pyccl/cosmology.py:318-331,505-549`, `pk2d.py:275-343`, `tk3d.py:215-255`, and `tracers.py:803-809` for native object handling.

Native cosmology copies the parameter structure but shares its array pointers;
parameter-array cleanup and cosmology cleanup are separate. Tracer collections
borrow individual tracers.
A replacement must distinguish owned storage, borrowed fields, shared
allocations, and temporary collections.

The maintained Python classes/functions are the behavior to preserve. SWIG
internals such as `.this`, `.thisown`, generated class names, and unpackable
value/status containers do not automatically need to become the replacement's
permanent design. Tests that use generated internals still have safety intent
that must survive.

Some exports may no longer be central to current public execution. Follow actual
consumers rather than translating every generated export mechanically.

### 9.2 Actual compatibility friction

The current generated code inserts NumPy's `import_array()` into an
int-returning module-execution function. The macro can return `NULL`, producing
the pointer-to-int diagnostic currently suppressed in
`pyccl/CMakeLists.txt:32-34`.

Historical commits `ba7a7d4a` in 2025 and `04d86964` in 2026 address this
SWIG 4.4+/modern-Clang/GCC compatibility problem. Earlier NumPy typemap
maintenance occurred in `4b9cb938` in 2024.

This is real evidence for a targeted repair. It is not proof that replacing the
whole binding implementation is cheaper. The review did not measure overall
binding-maintenance workload or a replacement's runtime performance.

### 9.3 Replacement comparison

| Technology | Potential advantage | CCL-specific cost | Assessment |
| --- | --- | --- | --- |
| Retain/modernize SWIG | Preserve current declarations, helpers, proxies and typemaps; fix specific compatibility problems incrementally | Continue generated-code/NumPy/ownership maintenance | Lowest-risk baseline for build cleanup |
| Cython | Python-oriented functions/types/properties, C declarations, memoryviews and compiled loops; can emit C without requiring C++ | Rewrite binding behavior, conversion policy, pointer ownership and statuses | Strongest replacement candidate for current Python+C/NumPy emphasis |
| CFFI out-of-line compiled mode | Compiler-checked C declarations, partial/opaque types, helpers and buffers | Explicit array/object/error policy; CFFI runtime; material GIL/Python-C-helper differences | Good if the native interface can genuinely be reduced |
| CFFI ABI mode | Load a native library without compiling a project-specific Python wrapper | Exact binary layouts/signatures, native loader, missing helper symbols and stable native-distribution policy | Poor default for current CCL |
| pybind11 | C++ object/array/ownership/error facilities; standard NumPy helper needs no NumPy build headers | C++ binding toolchain and translation of CCL-specific allocation/status behavior | Credible if C++ maintenance is acceptable |
| nanobind | C++17 array/owner facilities, standard ndarray support without NumPy build headers, and documented stable-ABI packaging options | Similar substantive rewrite; runtime backend tradeoffs in split mode | Worth considering if wheel-matrix reduction is important |
| ctypes | Standard-library foreign calls and no project binding-code generator | Manual declarations/layouts, loader, helpers, arrays, errors and lifetimes | Not a blanket simplification of this binding |
| Handwritten CPython extension | Full control and no binding-code generator | Project owns reference counting, conversion, types, buffers and interpreter compatibility | Least attractive maintenance default |

Cython's typed memoryviews do not automatically recreate SWIG's permissive
sequence/dtype/contiguity conversion. A `double *` C function still needs the
layout it expects. Cython permits explicit allocation, properties and pointer
factories, but those require maintained declarations and ownership choices.

pybind11/nanobind can call the numerical C implementation through C++ binding
code; they do not require rewriting numerical CCL in C++. Their convenient
ownership facilities do not know which CCL free routine belongs to a returned
pointer. Automatic C++ exception translation likewise does not interpret CCL
status fields.

Array conversion can create temporaries. Read-only acceptance, mutation
visibility, output copying, strides, and owner lifetime require deliberate
choices. nanobind's standard ndarray support requires explicit read-only
annotations where appropriate; broad framework support is not support for every
NumPy dtype.

### 9.4 GIL and callback qualifications

No project-specific SWIG directors, live Python callback bridges, or thread
release directives were found. `Pk2D.from_function` samples its callable in
Python before native construction (`pk2d.py:117-124`). This makes migration less
complex than a callback-heavy binding.

However, CFFI releases the GIL for foreign C calls and assumes those functions
do not use `Python.h`; it does not check Python exception state afterward.
Existing CCL helpers using `PyErr_*` cannot be moved unchanged.

CFFI migration needs an audit of globals, lazy native calculations, mutation,
borrowed storage and destruction. ctypes `CDLL` similarly releases the GIL.
Cython's `nogil` declaration permits a call without the GIL but does not release
it automatically. pybind11 and nanobind provide explicit GIL controls.

OpenMP is separate from Python GIL handling. A binding's threading capability
does not establish thread safety of mutable CCL state.

### 9.5 Recommendation

Retain SWIG for the initial environment/packaging changes. A new Python build
backend does not require a new binding technology, and a new binding technology
does not require Meson.

If binding changes are hard to understand or verify, compare Cython against the
current implementation on a realistic part of CCL: object creation/destruction,
vector results, failure/status handling, copied spline data, and parameters.

Consider compiled CFFI only when a simpler C-oriented interface is feasible.
Consider nanobind when its packaging advantages address an important,
demonstrated wheel-maintenance cost. Neither should be selected from a
hello-world example or toolkit performance claims alone.

The benefit must be less duplicated array/error/ownership knowledge and less
project-specific machinery. Simply translating every generated property and
export would move complexity rather than remove it.

Real adoption supports credibility, not a CCL recommendation by itself:
SimpleITK uses SWIG; SciPy uses Cython and pybind11; cryptography retains CFFI
alongside its Rust backend; jaxlib includes nanobind targets.

Sources: [F1]-[F13].

## 10. Reducing Source-Install Requirements And Wheel Counts

### 10.1 Pregenerated binding source

**Removing the source user's binding-generator requirement does not require replacing
SWIG.** Release maintainers can generate and include the wrapper C and required
Python proxy in the sdist, then explicitly configure source-release builds to
compile those outputs without invoking SWIG.

That changes the source-install workflow:

1. Maintainers generate and verify binding C and Python outputs for the release.
2. The sdist contains those outputs and their original inputs.
3. Source users provide the compiler/native prerequisites and compile the supplied C.
4. Source users do not need to invoke SWIG for that release.

Current CCL does not implement this workflow: it always invokes SWIG and does
not ship the generated files.

| Technology/policy | Requirement removed | Remaining responsibility |
| --- | --- | --- |
| Pregenerated SWIG | End-user SWIG invocation | Synchronize C/proxy/input files and generator version; check Python/NumPy/compiler compatibility |
| Pregenerated Cython | End-user Cython invocation | Supported policy choice, although current docs recommend build-time generation; maintain generated-source consistency |
| Pregenerated compiled CFFI | Can separate generation from compilation | Platform-sensitive generation may still need regeneration; CPython CFFI runtime remains |
| Direct C++ bindings | No separate binding-generator executable | Binding source, headers/library source and C++ compilation remain |
| ctypes | No project wrapper generation | Compatible native library and handwritten binding behavior remain |

Binary-wheel and Conda-package users already do not run SWIG locally. The main
beneficiaries are source users, including a possible Conda-binaries plus
PyPI-sdist policy. conda-forge already supplies SWIG, so removing the binding-generator requirement has
less benefit there than for arbitrary source installation.

Pregeneration moves compatibility and synchronization work to maintainers. It
does not remove native compilation, headers/libraries, linking, portability
checks, or the setuptools-scm problem.

### 10.2 Stable-ABI wheels

Stable-ABI, usually ABI3, packaging can reduce the number of wheels built per
Python version. It does not remove operating-system/architecture distinctions
or the need to test scientific behavior on supported interpreters.

| Option | Documented possibility | Qualification for CCL |
| --- | --- | --- |
| SWIG stable ABI | Support with generator-option restrictions | Custom NumPy typemaps and injected CPython code must meet restrictions independently |
| nanobind linked mode | Stable-ABI extensions for CPython 3.12+ | Requires migrated bindings and correct packaging |
| nanobind split mode | Python 3.10+ binding extension with version-specific internals in a separate runtime backend, not a Python build backend | Adds a runtime backend dependency and compatibility/platform responsibilities |
| pybind11 | Stable-ABI proposal examined was still open | Do not assume released ABI3 support from that proposal |

CPython's ABI, NumPy's ABI, CCL's native data layouts, and GSL/FFTW/OpenMP/C++
runtime compatibility are different contracts. Satisfying one does not
establish the others.

No CCL ABI3 build or wheel-count reduction was trialled. Treat it as a separate
evaluation if wheel maintenance is a major priority.

Sources: [F1], [F3], [F5], [F8], [F10], and [F12].

## 11. Decisions And Verification Before Changes

### Requirements discussion update (23 November 2026)

This update records agreements from the requirements discussion, not verified
capabilities or project-wide ratification. The review below remains historical;
its tool and distribution recommendations are hypotheses, not selections.

| Agreed requirement | Who needs it and what failure costs | Acceptance evidence |
| --- | --- | --- |
| Reliable contributor builds and rebuilds | Contributors otherwise waste time or validate stale native code. | Build from a clean checkout. Verify Python, C, header, and binding changes in a fresh interpreter without recreating the environment. A deliberate compile failure must return failure even with an older extension present. |
| Independent core CI result and exhaustive pre-merge coverage | Maintainers need a core result even when optional setup fails; downstream scientists need regressions in supported configurations caught before merge. | Every supported integration package subset and scientific feature combination passes on its assigned targets before merge. Tests can skip when dependencies are intentionally absent, but a skip cannot satisfy an assigned case. Induce a required integration setup failure and verify that merge is blocked while the core build and native and Python tests still report their own result. In the empty subset, a documented built-in calculation works and requesting an absent backend produces an actionable error. |
| Prebuilt Python installation and prepublication artifact checks | Downstream users without native build tools can be blocked by source-only releases or broken artifacts. | Install each exact supported prebuilt artifact in a clean environment without a compiler. Check version and import location outside the checkout, run a native-backed calculation, and exercise packaged data before publication. |
| Build and run with the approved Firecrown stack at NERSC | DESC users need CCL to coexist with compiled dependencies in their real workflow; incompatibilities can block analyses or waste allocations. | Confirm the approved stack with the workflow owner. Build from clean source on Perlmutter, record the actual compiler and native library selections, and verify a representative Firecrown calculation on compute nodes with the workflow's MPI and OpenMP settings. This is a compatibility requirement, not a requirement for CCL itself to use MPI or compile C++ or Fortran. No on-site build has been verified. |
| Native numerical tests without a public standalone C commitment | Contributors and maintainers need native regression coverage; the public interface is Python. | Build and run the expected nonzero native test suite and report failures. Inventory downstream use before removing historical C install behavior; neither a stable C interface nor removal of the install rules was agreed. |

Maintainers are to approve explicit OS, architecture, and Python target lists
for contributor builds, prebuilt artifacts, and pre-merge checks. Current
matrices are evidence, not support promises. Verify the actual interpreter and
architecture rather than trusting labels. Whether to run exhaustive coverage
on every target or on a reference target remains open. Documented integration
support groups are allowed if they meaningfully reduce CI cost and affected
users can accept them; no specific groups are approved. Editable installation,
automatic recompilation, and incremental speed are not hard requirements.

Open decisions and needed input:

- **CCL maintainers:** Approve supported targets and integration configurations;
  estimate the pre-merge matrix cost before setting its platform breadth.
- **Release and feedstock maintainers and affected downstream users:** Verify
  who needs pip-only prebuilt packages or generic end-user source installs, and
  how each retained channel can enforce the artifact gate. If conda-forge is
  retained, account for its need for a versioned source artifact separately
  from generic source installs. No channel has been selected for retirement.
- **DESC/NERSC workflow owner:** Confirm the approved Firecrown stack, workload,
  and verification cadence. The NERSC requirement does not settle generic
  source installs or support for other sites.

These agreements are criteria for comparing alternatives, including simplifying
the existing build. They do not choose tools or authorize implementation.

### 11.1 Choose priorities explicitly

| Most important outcome | Recommended direction | Important cost not to overlook |
| --- | --- | --- |
| Broad adoption and easy installation | Keep Conda and PyPI binaries; simplify common build and installed-package tests | Sdist-only pip is not equivalent to binary-wheel convenience |
| Fewer release failures with limited maintainers | Fix environments/build ownership first; consider Conda binaries plus PyPI sdist if wheel cost remains high | Source-build and feedstock maintenance remain |
| Every intended user accepts Conda ecosystem tools | Conda-only can be defensible with source, ownership, and release commitments | New pip-only installations cannot resolve releases from PyPI |
| Fast C and SWIG binding development | Persistent build directories, a documented recompilation command and coherent toolchains; compare Pixi, then Meson only if warranted | Environment sync does not replace the current `pip install -v -e .` rebuild step |
| One Python extension with managed native prerequisites | Reconsider separate native-install/fallback support before direct setuptools | Do not remove tests or existing behavior accidentally |
| Easier binding maintenance | Keep SWIG baseline; compare narrower Cython/compiled CFFI; evaluate pregeneration separately | Array/error/lifetime behavior still needs implementation |

Unsettled decisions include pip access, maintainer/feedstock coverage, supported
architectures/Python versions, required optional integrations, and standalone C
installation. This review does not assume a priority order among them;
recommendations that depend on these choices remain conditional.

### 11.2 Preserve useful existing behavior

- Reuse compiled objects rather than compiling the numerical implementation unnecessarily for multiple outputs.
- Keep dynamic versioning and the recent `setuptools_scm>=8,<10` constraint unless separately justified.
- Preserve scientific tests, benchmarks, existing tolerances, and platform-specific OpenMP/linking choices with historical rationale.
- Preserve native test-section behavior while improving discovery and zero-test handling.
- Keep supported native dependency acquisition modes unless source-build policy is intentionally changed.
- Keep trusted publishing if PyPI remains supported.
- Avoid blanket tool migrations, redundant wrappers/task layers, or a full cross-product of test environments without a demonstrated need.
- Do not promise Windows or nested CMake support merely because a redesign might make them possible.

Neither changing the Python build backend nor replacing bindings inherently fixes a
setuptools-scm hang, broken optional packages, or incorrect compiler/library
selection.

### 11.3 Bounded evaluation sequence

1. Correct interpreter/library assertions and separate core versus optional integration results without changing environment managers.
2. Add installed-package verification outside checkout/build directories, retaining broad scientific tests.
3. Evaluate scikit-build-core with CMake/SWIG unchanged; verify what custom code and feedstock workarounds disappear.
4. Compare current Conda setup with locks or Pixi independently. Measure setup instructions, repeated configuration, setup time, interpreter identity and package ownership.
5. Decide distribution policy from user needs and observed wheel costs; preserve old artifacts and stable source availability.
6. Evaluate binding replacement separately if justified, keeping the Python build backend fixed during that comparison.

Do not permanently support two binding implementations or multiple equivalent
build paths merely to facilitate a temporary comparison.

### 11.4 Required verification for a native build or Python build backend change

- Clean editable install and clean wheel install.
- Change C source, C headers, and SWIG `.i` inputs, run the documented recompilation command (`pip install -v -e .` for the current workflow), then verify the changed behavior in a fresh Python process. A backend migration must document and test its corresponding command.
- Repeat the build command with no source changes to check incremental behavior, and verify Debug/Release builds separately.
- Verify that the configured CMake generator and invoked executor agree. If Make and Ninja are supported after a change, test both configuration/generation and build execution, including packaging the resulting extension.
- Separate interpreter/configuration build directories.
- Correct Python modules, generated binding outputs and CosmicEmu data.
- Wheel from the exact release sdist without Git metadata.
- Selected native libraries, shared/static outputs, and OpenMP behavior.
- Deliberate configure/compiler failure, including when stale outputs exist.
- Coordinated conda-forge recipe use and installed-package acceptance.
- Fallback native libraries and installed C use if those remain supported.

### 11.5 Required verification for a binding change

- Existing public constructors/functions, numerical regressions and scientific benchmarks.
- Scalar/list/dtype/stride/read-only/empty/wrong-shape inputs and correct output shapes.
- Owned/borrowed native objects, independent copied outputs, parent/child lifetimes and cleanup.
- Constructor/status failure, exception classes/messages and validation before unsafe native access.
- Global-setting mutation and snapshots, freeze/reload behavior, context cleanup and pickle reconstruction.
- Deliberate GIL/concurrency behavior rather than toolkit-default assumptions.
- Source-release contents and installed-package behavior.
- Memory/sanitizer checks where practical; numerical agreement alone does not establish safe ownership.

## 12. Sources

External sources were consulted on 6 November 2026. Documentation and
repository branches may subsequently change.

### Environment sources

- [E1] [Miniforge](https://github.com/conda-forge/miniforge); [conda-forge compiler infrastructure and activation](https://conda-forge.org/docs/maintainer/infrastructure/#compilers-and-runtimes).
- [E2] [Conda environment management: locks, activation, and pip interoperability](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-environments.html).
- [E3] Project files: `pyproject.toml:1-3,27-32`, `CMakeLists.txt:47-103`, `pyccl/CMakeLists.txt:4-14`, `.github/environment.yml`.
- [E4] [conda-lock mixed pip support](https://conda.github.io/conda-lock/pip/).
- [E5] [Pixi workspace manifest: environments, tasks, platforms, and packages](https://pixi.sh/latest/reference/pixi_manifest/).
- [E6] [Pixi's Conda/PyPI integration and sequential solving](https://pixi.sh/latest/concepts/conda_pypi/).
- [E7] [uv native-build troubleshooting](https://docs.astral.sh/uv/reference/troubleshooting/build-failures/).
- [E8] [Nox](https://nox.thea.codes/en/stable/); [tox](https://tox.wiki/en/stable/).
- [E9] [Docker build input pinning and maintenance](https://docs.docker.com/build/building/best-practices/).
- [E10] [pip build-system and isolation contract](https://pip.pypa.io/en/stable/reference/build-system/); [PEP 660 editable-install contract](https://peps.python.org/pep-0660/).

### Native build and packaging sources

- [B1] [scikit-build-core getting started, including SWIG](https://scikit-build-core.readthedocs.io/en/stable/guide/getting_started.html).
- [B2] [CMake discovery and installation with core](https://scikit-build-core.readthedocs.io/en/stable/guide/cmakelists.html).
- [B3] [Core editable support and experimental rebuilding](https://scikit-build-core.readthedocs.io/en/stable/configuration/editable.html).
- [B4] [Core dynamic metadata and setuptools-scm](https://scikit-build-core.readthedocs.io/en/stable/configuration/dynamic.html).
- [B5] [Setuptools extension/SWIG support](https://setuptools.pypa.io/en/latest/userguide/ext_modules.html); [custom-build/editable responsibilities](https://setuptools.pypa.io/en/latest/userguide/extension.html).
- [B6] [meson-python editable rebuilding and resource handling](https://meson-python.readthedocs.io/en/latest/how-to-guides/editable-installs.html).
- [B7] [Meson custom targets](https://mesonbuild.com/Reference-manual_functions.html#custom_target); [external project support](https://mesonbuild.com/External-Project-module.html).
- [B8] [SciPy build metadata](https://raw.githubusercontent.com/scipy/scipy/main/pyproject.toml).
- [B9] [NumPy build metadata](https://raw.githubusercontent.com/numpy/numpy/main/pyproject.toml).
- [B10] [Classic scikit-build documentation](https://scikit-build.readthedocs.io/en/latest/).
- [B11] [SimpleITK core/SWIG/setuptools-scm configuration](https://raw.githubusercontent.com/SimpleITK/SimpleITK/master/pyproject.toml).

### Distribution sources

- [D1] [Pinned pyccl recipe: source, dependencies, tests, and maintainer](https://github.com/conda-forge/pyccl-feedstock/blob/96db738127ce64cf483baad097eb733958fe3487/recipe/recipe.yaml).
- [D2] [Feedstock build script](https://github.com/conda-forge/pyccl-feedstock/blob/96db738127ce64cf483baad097eb733958fe3487/recipe/build.sh); [patch disabling CCL's own build calls](https://github.com/conda-forge/pyccl-feedstock/blob/96db738127ce64cf483baad097eb733958fe3487/recipe/remove_setuptools_build.patch).
- [D3] [Feedstock rattler-build, automation, and testing configuration](https://github.com/conda-forge/pyccl-feedstock/blob/96db738127ce64cf483baad097eb733958fe3487/conda-forge.yml).
- [D4] [Public Conda package records](https://api.anaconda.org/package/conda-forge/pyccl); [3.3.6 update record](https://github.com/conda-forge/pyccl-feedstock/pull/58).
- [D5] [PyPI 3.3.6 files and timestamps](https://pypi.org/pypi/pyccl/3.3.6/json).
- [D6] [PyPA overview: audience and source/binary distribution choices](https://packaging.python.org/en/latest/overview/).
- [D7] [Firecrown installation documentation](https://firecrown.readthedocs.io/en/latest/); [source and environment declarations](https://github.com/LSSTDESC/firecrown).
- [D8] [GNU GSL licensing statement](https://www.gnu.org/software/gsl/); project `LICENSE` and `pyproject.toml`.

### Binding sources

- [F1] [SWIG 4.5 Python manual](https://www.swig.org/Doc4.5/Python.html); [official releases](https://www.swig.org/download.html).
- [F2] [NumPy SWIG typemap behavior](https://numpy.org/doc/stable/reference/swig.interface-file.html); [NumPy's maintained numpy.i](https://github.com/numpy/numpy/blob/main/tools/swig/numpy.i).
- [F3] [Cython source-distribution policy](https://cython.readthedocs.io/en/latest/src/userguide/compilation_setuptools.html#distributing-cython-modules); [CMake/core integration](https://cython.readthedocs.io/en/latest/src/userguide/compilation_scikit_build.html).
- [F4] [Cython external C](https://cython.readthedocs.io/en/latest/src/userguide/external_C_code.html); [typed memoryviews](https://cython.readthedocs.io/en/latest/src/userguide/memoryviews.html); [pointer-wrapping extension types](https://cython.readthedocs.io/en/latest/src/userguide/extension_types.html).
- [F5] [CFFI compiled/ABI modes, source generation, and threading](https://cffi.readthedocs.io/en/latest/overview.html).
- [F6] [CFFI buffers, ownership, GIL and Python.h qualifications](https://cffi.readthedocs.io/en/latest/ref.html); [declarations and compiler-completed types](https://cffi.readthedocs.io/en/latest/cdef.html).
- [F7] [pybind11 NumPy arrays and conversion](https://pybind11.readthedocs.io/en/stable/advanced/pycpp/numpy.html); [ownership policies](https://pybind11.readthedocs.io/en/stable/advanced/functions.html).
- [F8] [pybind11 GIL handling](https://pybind11.readthedocs.io/en/stable/advanced/misc.html#global-interpreter-lock-gil); [stable-ABI proposal](https://github.com/pybind/pybind11/pull/6198).
- [F9] [nanobind array constraints and owners](https://nanobind.readthedocs.io/en/latest/ndarray.html); [tool requirements](https://nanobind.readthedocs.io/en/latest/installing.html).
- [F10] [nanobind ABI3 packaging](https://nanobind.readthedocs.io/en/latest/packaging.html); [split mode/runtime backend](https://nanobind.readthedocs.io/en/latest/split_mode.html).
- [F11] [ctypes contracts and risks](https://docs.python.org/3/library/ctypes.html); [NumPy ctypes helpers](https://numpy.org/doc/stable/reference/routines.ctypeslib.html).
- [F12] [CPython extension types](https://docs.python.org/3/extending/newtypes_tutorial.html); [stable ABI](https://docs.python.org/3/c-api/stable.html); [NumPy ABI guidance for packages that depend on NumPy](https://numpy.org/doc/stable/dev/depending_on_numpy.html).
- [F13] [SciPy Cython/pybind11 requirements](https://github.com/scipy/scipy/blob/main/pyproject.toml); [cryptography CFFI requirements](https://github.com/pyca/cryptography/blob/main/pyproject.toml); [jaxlib nanobind targets](https://github.com/jax-ml/jax/blob/main/jaxlib/BUILD).

### Project and execution evidence

- `setup.py`, `pyproject.toml`, `CMakeLists.txt`, `pyccl/CMakeLists.txt`, and `cmake/Modules/`.
- `Makefile`, `MANIFEST.in`, `.github/environment.yml`, and `.github/workflows/`.
- `CONTRIBUTING.md`, `readthedocs/source/developer_installation.rst`, `readthedocs/source/terms.rst`, and `readthedocs/source/understanding_the_python_c_interface.rst`.
- Existing `build/CMakeCache.txt`, `build-c-tests/CMakeCache.txt`, Conda/Python package metadata, and `otool -L pyccl/_ccllib.so` output.
- The Actions run links and test results in Section 4.
