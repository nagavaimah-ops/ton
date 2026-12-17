# TON repository

This monorepo contains the TON node and validator, lite-client, tonlib, and
language tools including the FunC compiler. See `README.md` for the project
overview and platform-specific build instructions.

## Working in this repository

- Inspect the relevant component and its existing patterns before making changes.
- Keep changes focused and run the relevant tests for the affected component.
- Follow the path-specific instructions in `.claude/rules/` when they apply.
- For native builds, use the instructions in `README.md`; on Windows, see its
  Windows section for Visual Studio and CMake prerequisites.
- Native tests run with `ctest` from the build directory. See `doc/Tests.md` for
  test build targets and more details.
- Python development tools and test configuration are defined in
  `pyproject.toml`. Follow `.claude/rules/python-general-rules.md` for Python
  checks and `.claude/rules/tlb-codegen.md` for TL-B code generation.

The `master` branch is the mainnet stable branch. See the updates flow and
pull request rules in `README.md` before proposing changes.
