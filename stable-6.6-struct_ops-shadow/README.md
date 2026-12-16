# linux-6.6.y: complete the struct_ops shadow-variable series (alternative to reverting 20514c749)

Base: v6.6.165 (0ad7a9343, `base-commit:` recorded in each patch).

| # | Upstream | Subject | Notes |
|---|----------|---------|-------|
| 1 | 3644d285462a | libbpf: Set btf_value_type_id of struct bpf_map for struct_ops. | clean |
| 2 | 69e4a9d2b3f5 | libbpf: Convert st_ops->data to shadow type. | needs `obj = map->obj` (6.6 lacks 9e926acda0c2) |
| - | a7b0fa352eaf | bpftool: Generated shadow variables for struct_ops maps. | already in 6.6.y as 20514c749 |
| 3 | f2e81192e07e | bpftool: Add an example for struct_ops map and shadow type. | doc only, optional |
| 4 | c2a0257c1edf | bpftool: Cast pointers for shadow types explicitly. | not in the original series; C++ fix for generated code; test_cpp.cpp hunk dropped |
| 5 | 2a24e2485722 | bpftool: Use __typeof__() instead of typeof() in BPF skeleton | Fixes: c2a0257c1edf and 00389c58ffe9 (in 6.6) |
| - | 0623e7331794 | selftests/bpf: Test if shadow types work correctly. | NOT backportable: needs struct_ops in modules (v6.9) |

Backport notes use `[ shung-hsi.yu: ... ]`; add your Signed-off-by before sending.

## Verification (QEMU/TCG via virtme-ng, kernel 6.6.165 + patches 1-5)

- selftests/bpf `test_progs` builds with clang-18; all 598 skeletons generate,
  including bpf_cubic/bpf_dctcp/bpf_dctcp_release (the CI failure).
- `test_progs -t bpf_tcp_ca,dummy_st_ops,skeleton,subskeleton`: 21/21 subtests OK
  (log in local-test-only/test_progs-qemu.log).
- `local-test-only/` holds two 6.6-only subtests (not for submission) that replace
  the upstream selftest: swap `init` and set `flags` through `skel->struct_ops.*`,
  and check that an invalid shadow `flags` value is rejected at attach (-EINVAL).
- A struct_ops skeleton compiles as C++ (`g++ -std=c++17 -Wall -Werror`).

## Caveat

Replacing or nulling a program through the shadow type leaves the original
struct_ops program unreferenced. On 6.6 it then fails to load unless autoload is
disabled for it, as the upstream selftest also does. Upstream fixed that later
(fe9d049c3da "libbpf: Sync progs autoload with maps autocreate for struct_ops
maps", plus a chain of follow-ups), which is outside this series.
