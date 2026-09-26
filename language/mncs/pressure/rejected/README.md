# Known-failing reproducers

Every `.mncs` file in this directory is rejected at elaboration by
design. They are the minimized negative cases behind the
`ENG-PRESSURE-*` ledger entries in `docs/PRESSURE.md`. Do not "fix" them
into compiling: a fix belongs in `mncs-language`, after which the file
should be re-verified and either promoted to a passing pin or deleted.

Promoted 2026-09-26 (no longer reproduce on the current toolchain — see
`docs/PRESSURE.md` for evidence): `n0005` → `pressure.shift_op`
(ENG-PRESSURE-0005), `n0007`/`n0007lib` → `pressure.enum_record` /
`pressure.enum_record_lib`, `n0007b` → `pressure.enum_seq`
(ENG-PRESSURE-0007), `n0011a`/`n0011b`/`n0011lib` → `pressure.nest_arg` /
`pressure.nest_result` / `pressure.nest_lib` (ENG-PRESSURE-0011). Their
behaviors are now pinned by `tests/corpora/pressure-pins.json`
(`shrop`, `shrneg`, `seqpay`, `recpay`, `nested`, `crossarg`,
`crossres` cases).

Verify one (expects exactly the listed codes, non-zero exit):

```sh
export MNCS_LIBRARY_PATH=<mncs-language>/library:<mncs-engine>/language/mncs
mncs source-study language/mncs/pressure/rejected/<file>.mncs
```

| file | pressure | expected diagnostics |
| ---- | -------- | -------------------- |
| `n0004.mncs` | 0004 | `MNE142` (bound must be 1..32) + `MNE102` cascade |
| `n0010.mncs` | 0010 | `MNE102` + `MNE194` (u64 traversal domain; the historical `MNB101` is gone — `MNE194` is the below-0.13 refusal) |
| `n0018.mncs` | 0018 | `MNE105` (over-long sequence type) + `MNE186` cascade |
| `n0019.mncs` | 0019 | `MNP006` + `MNP007`/`MNP014`/`MNP053`/`MNP054`/`MNP061`/`MNP064`/`MNP213` (generic record header; the historical `MNP123` family is gone — generic *records* stay unimplemented while generic-argument *inference* landed in profile 0.13) |
| `n0020.mncs` | 0020 | `MNP157` + `MNP061` desync (repeat literal) |
| `n0021.mncs` | 0021 | `MNE110` (rebinding in the same scope) |

Re-verified 2026-09-26 against `mncs 0.1.0` at each file's pinned
profile: `n0004`, `n0018`, `n0020`, `n0021` reproduce exactly as listed;
`n0010`/`n0019` still reject with the updated codes above. All six are
profile-gated: Source Profile 0.13 admits counted iteration to 1024,
u64 domains, 1024-lane sequences, repeat literals, same-scope
shadowing, and generic-argument inference, so these reproducers dissolve
under a profile migration (see `docs/PRESSURE.md`).
