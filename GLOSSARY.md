# CCL

The Core Cosmology Library provides numerical cosmology calculations through a public Python interface.

## Language

**Prebuilt CCL package**:
A Python release artifact that contains CCL's already-compiled native extension, so installing it does not require the user to compile CCL.
_Avoid_: No-compilation package

**CCL source install**:
An installation in which the user's build environment compiles CCL's native extension from source before installing the Python package.

**Standalone C installation**:
An installation for client code that compiles and links directly against CCL's C interface rather than using its public Python interface. This is distinct from building CCL's internals or running native tests.

**Supported integration package subset**:
The set of optional scientific integration packages installed in an environment that CCL commits to support. In the empty subset, no optional scientific integration packages are installed.

**Integration support group**:
A documented set of scientific integration packages that CCL supports as a unit, without promising support for installing its members individually.

**Supported scientific feature combination**:
The scientific features and backends that a workflow uses together and that CCL commits to support.

For example, an environment can have both CAMB and CLASS installed. If a calculation selects CAMB as its transfer-function backend, it uses CAMB for that purpose, not CLASS.
