# Open Source Contributions

A record of my contributions to open-source projects, including bug fixes, improvements and upstream integration.

---

## Linux Test Project (LTP)

### Fix NULL Pointer Dereference in `tst_cg_require()`

- **Language:** C
- **File:** `lib/tst_cgroup.c`
- **Status:** Merged

Identified and fixed a NULL pointer dereference in `tst_cg_require()`, where `ctrl->ctrl_name` was accessed before validating whether `ctrl` was NULL.

Moved the initialization of `base` and the cgroup v2 validation after the NULL check, preventing the invalid pointer access when an unknown controller is encountered.

**Technical Focus:**
- C programming
- Pointer safety
- Defensive programming
- Linux test infrastructure

**Commit:** `9a1c2108be9764c148c88d45a45ed8e880457216`

---

### Add `needs_debugfs` Flag to `tst_test`

- **Language:** C
- **Status:** Review in progress

Proposed adding a `needs_debugfs` flag to the LTP test infrastructure, allowing tests to declare their dependency on debugfs.

The patch received maintainer feedback regarding the relationship between `needs_debugfs` and `needs_root`.

**Technical Focus:**
- C programming
- Linux test infrastructure
- API design
- Upstream code review

**Status:** Review feedback received; merge not yet confirmed.
