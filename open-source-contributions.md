# Open Source Contributions

A record of my contributions to open-source projects.

---

# Linux Test Project (LTP)

## Fix NULL Pointer Dereference in `tst_cg_require()`

**Status:** Merged

**Language:** C

**Area:** Linux

**File:** `lib/tst_cgroup.c`

**Commit:** [`9a1c2108`](https://github.com/linux-test-project/ltp/commit/9a1c2108be9764c148c88d45a45ed8e880457216)

### Technical Description

Identified and fixed a NULL pointer dereference in `tst_cg_require()`, where `ctrl->ctrl_name` was accessed before validating whether `ctrl` was NULL.

Moved the initialization of `base` and the cgroup v2 validation after the NULL pointer check, preventing the invalid pointer access when an unknown controller is encountered.

### Documentation

- [Technical article on Medium](LINK_DO_PRIMEIRO_ARTIGO)
- [Merge follow-up on Medium](https://medium.com/@harrisoonn/my-linux-test-project-ltp-contribution-was-merged-623dd962e0aa?sharedUserId=harrisoonn)
