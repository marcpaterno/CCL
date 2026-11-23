# CCL Build System Requirements

**Status:** Requirements agreed in the 23 November 2026 discussion, pending project-wide ratification and the decisions listed below. This specification is not evidence that the current build meets the requirements.

## Scope

The build system must serve contributors who build and test changes, maintainers who need trustworthy merge and release checks, and DESC and other supported downstream scientists who need a working Python package. At NERSC, it must also serve the team that builds and runs CCL as part of the Firecrown stack.

The specification covers source builds for contributors and the named HPC workflow, CI, and validation of release artifacts. It does not select an environment manager, build backend, native build tool, binding generator, publishing channel, or CI job layout. Simplifying the existing build is an alternative to replacing it. Editable installation, automatic native rebuilding, and incremental rebuild speed are preferences at most, not hard requirements. Existing CI labels, artifacts, C install rules, and dependency fallbacks are evidence of historical behavior, not support commitments.

Use [the project glossary](GLOSSARY.md) for the distinction between a prebuilt CCL package, a CCL source install, and a standalone C installation, and between a supported integration package subset and a supported scientific feature combination. Here, **core** means CCL and its required dependencies, with no optional scientific integrations. An **assigned case** is a supported subset or feature combination paired with the target on which it must be verified. A **target** identifies an OS, architecture, and Python version or version range for a named workflow.

## Agreed Requirements

### BUILD-01: Reliable Contributor Builds and Rebuilds

**Requirement.** A contributor must be able to follow documented steps to build CCL from a clean checkout, then rebuild after changes to Python code, C source, headers, or binding inputs without recreating the environment. Build failures must be visible to the caller and must not be reported as success because previously generated files still exist.

**Rationale.** A stale extension can make contributors test code they did not intend to test. In the November 19 macOS CI run, the editable install reported success even though the native extension build had failed.

**Acceptance check.** On each approved contributor target, start from a clean checkout and a fresh environment containing the documented prerequisites. Build and verify a native-backed calculation. Apply four controlled changes, one each to Python, C, a header, and a binding input; for each, follow the documented procedure and assert the expected changed result in a fresh Python process, reusing the environment. Restore valid sources, build successfully, then introduce a deliberate compiler error with the older extension still present. The documented build command must return a nonzero status and show the compiler failure.

### SUPPORT-01: Explicit Targets and Verified Identity

**Requirement.** CCL maintainers must approve explicit OS, architecture, and Python coverage separately for contributor builds, prebuilt releases, and pre-merge validation. A validation result must identify the interpreter and architecture that actually ran, and must not count towards a target it did not exercise.

**Rationale.** Contributors and downstream users need to know what the project supports. Maintainers cannot infer that from today's unequal CI and packaging matrices or from job labels: a Linux job labelled Python 3.14 ran Python 3.12 after dependency resolution.

**Acceptance check.** Review the approved workflow-specific target lists and map each declared target to its verification evidence. Check that results record the effective OS, architecture, and Python version after environment setup, and compare those values to the assigned target. Run a deliberately mismatched interpreter case and verify it cannot produce a passing result for the requested target. The lists themselves remain pending under D1.

### CI-01: Independent Core Result

**Requirement.** Pre-merge CI must report the core CCL build, native numerical tests, and core Python tests independently of optional integration setup. A failed required integration case still blocks merge.

**Rationale.** When optional package builds failed before CCL installation on macOS, maintainers had no result for CCL itself. Independent reporting distinguishes a core regression from an integration failure without excusing either.

**Acceptance check.** Make an integration unavailable in a required case. Verify that the integration case records failure and merge is blocked, while the core build, native tests, and core Python tests run and report a separate result. In another run, cause a known core test failure and verify that the core result fails and blocks merge. Neither check requires a particular job layout.

### CI-02: Exhaustive Coverage of Supported Combinations Before Merge

**Requirement.** Every supported integration package subset and every supported scientific feature combination must run and pass on its assigned targets before merge. These are distinct obligations: co-installing two packages does not prove that their features work together, and invoking each feature does not prove that missing or co-installed packages are handled correctly. Tests may skip when their prerequisites are intentionally absent from a case; a skip, collection failure, missing result, or dependency that fails to install or load cannot satisfy assigned coverage.

**Rationale.** Scientists need CCL to work in the configurations it promises. A single environment containing most integrations can mask absence-related failures and does not establish the behavior of each supported subset.

**Acceptance check.** For the proposed merge revision, compare the test results with the complete approved list of assigned cases. For each package subset, record which optional integration packages are available and verify both the declared presences and absences. For each feature combination, exercise the declared scientific workflow and check its result against its expected result or numerical tolerance. The number of required cases passed must equal the number assigned. Demonstrate that an expected skip in a case without a dependency is allowed, while skipping the corresponding required test in a case assigned to exercise that dependency prevents merge.

**Scope rule.** CCL may support integrations as documented groups rather than promise that each member works independently. Before approving a group, maintainers must compare the covered case counts and estimated CI cost with and without grouping, and confirm that affected users can accept the restriction. Grouping cannot remove coverage of the empty subset or any configuration that remains supported. No particular group or platform assignment is approved yet.

### CI-03: Core Works Without Optional Integrations

**Requirement.** With no optional scientific integrations installed, users must be able to import CCL and run documented built-in workflows. Explicitly requesting a missing backend must produce an actionable error rather than silently substituting a different scientific model. The default workflow is not required to be integration-free by this agreement.

**Rationale.** Scientists need to know which workflows work in a minimal environment and must not unknowingly get results from a different model. The empty subset verifies that integrations called optional are not needed for core use.

**Acceptance check.** In the empty-subset environment, verify that optional packages are absent, import CCL, and run an explicitly selected built-in native-backed calculation against a reference value within a documented tolerance. Request an absent backend and assert that the error identifies the missing dependency or backend and gives the user a way to resolve the failure. Assert that no successful result from a substitute backend is returned.

### CI-04: Native Numerical Regression Tests

**Requirement.** Contributors and CI must be able to build and run CCL's native numerical test suite. A failed native test or an unexpected zero-test run must not count as a pass. The C interface is an implementation detail; running these tests does not require offering a public standalone C installation or stable C interface.

**Rationale.** Native tests catch regressions in the numerical implementation independently of the Python wrapper. Shipping headers or a shared library to external C clients is a separate responsibility, not a prerequisite for this coverage.

**Acceptance check.** Build the native tests from a clean checkout and verify that the intended nonzero set runs and passes. Introduce a failing native assertion and verify the core check fails and blocks merge. Run with a selector matching no tests and verify it cannot satisfy the required check. Use the expected test set for the revision, not a permanently fixed historical test count. Before removing historical C install behavior, inventory downstream use and record the impact decision under D9.

### RELEASE-01: Supported Prebuilt Python Installation

**Requirement.** Intended downstream Python users must have a supported way to install CCL without compiling CCL themselves or provisioning a native build toolchain. This is a requirement for a prebuilt package, not a commitment to a particular registry, installer, or package format.

**Rationale.** Scientists in managed environments may lack compilers or permission to install build tools. A source archive can be useful, but does not satisfy this requirement for them.

**Acceptance check.** For each downstream environment the project commits to serve, demonstrate at least one supported prebuilt route in a clean representative environment with no compiler or development headers. Installation must select a compatible binary artifact and complete without falling back to a source build. Outside the checkout, import the installed package and verify a native-backed result against a documented reference and tolerance.

### RELEASE-02: Prepublication Artifact Gate

**Requirement.** Every prebuilt artifact in a supported release route must pass an installed-package smoke test before it becomes available to users. A checkout test, a test of a different artifact, or a post-publication check does not satisfy the gate. The gate is not a requirement to rerun the entire scientific suite for every artifact.

**Rationale.** CI can pass against the checkout while the release is missing a generated binding, native dependency, or data file. An import alone does not prove an installed artifact can perform its intended work.

**Acceptance check.** Match the tested artifact to the publication candidate by digest or immutable artifact ID. In a clean environment without a compiler, install that candidate and test from outside the source and build trees. Assert the expected release version and import location; verify a native-backed calculation against a known result; and exercise packaged data, for example by loading a distributed emulator data file and confirming the operation succeeds. Demonstrate that publication cannot proceed for an artifact with missing or failing evidence. For an independently managed channel, obtain maintainer confirmation and evidence of equivalent enforcement before counting that channel as satisfying this requirement.

### HPC-01: Build and Run With the NERSC Firecrown Stack

**Requirement.** CCL must be buildable from source on NERSC Perlmutter using the site-approved tools and native dependencies for the actual DESC Firecrown workflow. The resulting Python package must coexist with the C, C++, and Fortran components and OpenMP and MPI runtimes that workflow uses. The build must honor the selected Python, compiler, and native dependencies rather than silently substituting incompatible inputs. This does not require CCL itself to use MPI or compile C++ or Fortran.

**Rationale.** An isolated `pyccl` import or a generic Linux CI pass cannot show that Firecrown's compiled stack will load and work together on compute nodes. A runtime or binary compatibility failure can block analyses or waste an allocation.

**Acceptance check.** Have the DESC/NERSC workflow owner confirm the approved stack and workload. Build from clean source on Perlmutter and compare the actual Python, compiler, linked native libraries, and relevant runtime selections against that stack. From outside the checkout, run a representative Firecrown calculation that calls the installed CCL on compute nodes using the workflow's MPI launch and OpenMP settings. Require a successful job, the expected runtime selections, and a result within the workload's agreed numerical tolerance. Capture the configuration, build and job evidence, and result. The approved stack, workload, and test cadence are pending; no on-site pass has been established.

## Open Questions and Pending Decisions

All items below are open. The timing column identifies the decision each item must inform, not a calendar deadline. For each response, record the decision, accountable owner, supporting evidence, and any affected requirement or target.

| ID | Question | Who should answer | Evidence or decision to record | Resolve before |
| --- | --- | --- | --- | --- |
| D1 | Which OS, architecture, and Python versions must CCL support for contributor builds, prebuilt releases, and pre-merge CI, respectively? | CCL maintainers with DESC and downstream representatives | Three approved target lists with the workflow and users served by each. Identify differences from today's matrices; do not infer support or retirement from the differences alone. | Selecting a build approach or narrowing existing coverage. |
| D2 | Which integrations, installed subsets, and scientific feature combinations will CCL support? Which, if any, should be required, supported only in groups, or no longer supported? | Scientific maintainers and affected downstream users | An inventory of workflows and valid combinations, including empty-subset built-in workflows and any defaults that need an integration. For each proposed grouping, change, or removal, record affected users, trade-offs, and case-count and cost estimates. | Finalizing the CI case inventory. |
| D3 | Must exhaustive coverage run on every approved pre-merge target, or on a reference target with specified checks elsewhere? | CCL and CI maintainers | A case-to-target assignment, candidate case counts, and representative CI runtime and runner-capacity estimates. For a reference target, name the checks that address platform-specific risks elsewhere. Exhaustive coverage before merge remains required on the assigned targets. | Committing to a validation matrix or choosing a build approach that depends on its cost. |
| D4 | Which supported downstream users must install a prebuilt package with pip and cannot adopt a Conda environment? | Release maintainers and affected downstream project or environment owners | Named workflows, their installation constraints and targets, and concrete consequences if pip-installable binaries cease to be available. | Proposing to retire or reduce existing wheel coverage. |
| D5 | Which channels, including PyPI and conda-forge, should remain supported, and how can each enforce the artifact gate? | CCL release maintainers and the conda-forge feedstock maintainer | Per-channel support and ownership decisions, evidence that the exact artifact can be checked before publication, and any transition plan. If retaining conda-forge, identify the versioned, checksummed source artifact and update mechanism separately from whether CCL ships PyPI wheels. | Selecting or removing a release route. |
| D6 | Apart from contributor builds, the NERSC workflow, and any retained feedstock, does CCL need to support generic end-user source installation? | CCL maintainers, managed-site users, and other source consumers | Named use cases and acceptable prerequisites, including whether users must supply native libraries or may rely on build-time downloads. If required, define a check that builds the exact released source artifact without Git metadata using only documented prerequisites, then verifies the installed package outside the checkout. | Changing or retiring generic source installation or dependency fallback behavior. |
| D7 | What is the approved Perlmutter Firecrown build and runtime configuration, and what calculation demonstrates compatibility? | DESC/NERSC and Firecrown workflow owners | Approved tools or modules, library and runtime constraints, permitted ways to acquire dependencies, expected MPI/OpenMP settings, a representative workload, and its reference result and tolerance. | Claiming HPC compatibility or ruling out an alternative based on assumptions about the site. |
| D8 | Who runs the on-site acceptance check, when must it pass, and are there additional HPC sites with a required workflow? | DESC/NERSC workflow owner and CCL maintainers | A named verification owner, access and cadence, and any additional site with a named user workflow and acceptance criteria. | Establishing the ongoing HPC verification policy. |
| D9 | Does any downstream code depend on the current standalone C install behavior, and what notice or migration would it need if that behavior changes? | CCL maintainers and any identified direct C consumers | Known consumers and impact, or a record of the search if none are identified, plus a maintainer decision on transition. This does not reopen a public C API commitment. | Removing or materially changing the existing C install rules. |

## Evidence and Use

- [CCL Build System Review](BUILD_SYSTEM_REVIEW.md) documents the November 6 baseline and subsequent requirements discussion. Its tool recommendations are hypotheses.
- The [November 10 CI run](https://github.com/LSSTDESC/CCL/actions/runs/42734263701) illustrates integration setup failures that suppressed core results. The [November 19 CI run](https://github.com/LSSTDESC/CCL/actions/runs/44618176339) illustrates a masked native build failure and incorrect interpreter coverage. Its Ubuntu numerical assertion failures were not established to be build failures.
- The [PyPI release workflow](.github/workflows/publish.yml), [published PyPI artifacts](https://pypi.org/project/pyccl/3.3.6/#files), and [conda-forge recipe](https://github.com/conda-forge/pyccl-feedstock/tree/96db738127ce64cf483baad097eb733958fe3487/recipe) describe different workflows. The feedstock currently consumes the PyPI source archive, not the wheels.
- The [CCL Terms of Reference](readthedocs/source/terms.rst) establish the maintained public Python interface. NERSC documents multiple [compiler choices](https://docs.nersc.gov/development/compilers/) and [Python environments](https://docs.nersc.gov/development/languages/python/nersc-python/); its documentation does not identify the approved DESC Firecrown stack.

Use the requirement IDs and acceptance checks to compare alternatives, including simplifying the current build. Where a comparison depends on an open decision, state the dependency explicitly rather than treating an unresolved assumption as policy.
