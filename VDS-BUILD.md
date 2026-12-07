# VDS build record

Fork of skiptools/skip-lib. Patches live on `vds/<upstream-version>` branches.

## vds/1.4.5 (upstream 1.4.5, carried from 1.4.4-vds.7)

Base: upstream tag `1.4.5` (37b9ad7). Head: this branch's HEAD. Built from PR #1 (`rebase/1.4.5`) head `b5096e9`, which
cherry-picks the 1.4.4-vds.7 line onto `1.4.5`. Verified tree-equal to that PR head.

Carried patches (one commit each, same subject as on 1.4.4-vds.7):

| Commit (1.4.5 line) | From 1.4.4-vds.7 | Subject |
| --- | --- | --- |
| dc39b39 | ee088bc | VDS 1.4.4+vds.1: O(1) Set.insert/remove/update and Array.last on the JVM |
| b1ef3df | bc613f8 | RNABrowser-fiea.15: retain canonical Set members through hash lookups |
| 7e3b5fe | dd25b07 | RNABrowser-fiea.24: correct intersection and nullable symmetric difference |
| eab591c | 9242796 | Preserve collection and erased-value semantics across the VDS runtime (also carries the UByte.max fix, see below) |
| 67bb069 | fd30fcf | Model existing scalar String conversions for nested overload resolution |
| 4356ca8 | fa7f645 | Depend on Skip packages by upstream version ranges (RNABrowser-fiea.28) |
| f34a3c4 | d2663a0 | Keep AnyHashable a typealias for Hashable (RNABrowser-fiea.30) |
| c140cc4 | e52d248 | Declare abs(_: Float) (RNABrowser-fiea.28) |
| 2251e33 | 6824909 | Log unexpected platform failures retained by Task Deferreds (1.4.4-vds.5) |
| 09e63db | 7fa2c17 | Redact Task failure messages unless host enables debug diagnostics (1.4.4-vds.6) |
| b7ac9ac | 670fc4f | Format unsigned integers correctly in String(format:) and fix UInt8.max |
| b5096e9 | c82bed0 | Route String(format:) through unsigned argument conversion (1.4.4-vds.7) |

Dropped patches:

- 5eced48 "Update license [skip ci]": identical commit already on upstream 1.4.5 (`git merge-base --is-ancestor 5eced48 1.4.5`).
- Upstream 1.4.4..1.4.5 changes (#53 CI runner, #55 TestJSONEncoder, #56 Codable encoding of optional, nullable-valued
  and nested dictionaries) are present in the tree, byte-identical to upstream on Codable.kt, CodableTests.swift,
  TestJSONEncoder.kt and ci.yml. They are not VDS patches.

Merge commits on 1.4.4-vds.7 not carried (their content is covered by the tree-equality check above): 441c66f,
14090d7 (merge of upstream/main), e293e52.

Conflicts and placement notes:

- The `UByte.Companion.max` fix (Byte to UByte) appears in both 9242796 and 670fc4f on the old line. On this line it
  lives in eab591c. The 670fc4f hunk in b7ac9ac is therefore absent, and the final Numbers.kt matches the old line.
- Package.swift is unchanged from the 1.4.4-vds.7 line; it still uses upstream ranges (`skip from 1.9.6`,
  `skip-unit from 1.7.1`). The pins that select VDS revisions live in the root app manifests.

Tests run (2026-12-06, Mac Pro, under `/usr/bin/lockf` heavy lock, DEVELOPER_DIR=Xcode, JDK 21, ANDROID_HOME set):

- `swift build`: Build complete.
- `swift test`: XCTest 8 executed, 0 failures (includes XCSkipTests, which runs Gradle `testDebug`: JUnit 267 passed, 0 failed).
  Swift Testing: 251 tests in 31 suites passed.
- Required local setup: `.swiftpm/configuration/mirrors.json` mapping skiptools/skip and skiptools/skip-unit to the
  vindhyadatascience mirrors, and a Package.resolved pinning skip 2e3f8365 (1.9.20-vds.1) and skip-unit f3d12211
  (1.7.2-vds.3). Without these, SwiftPM resolves upstream skip 1.9.24, and the CompilerGapRuntimeTests.swift
  transpile fails ("Skip cannot translate ..."). The tag 1.4.4-vds.7 fails the same way under upstream pins.

## Licence (RNABrowser-58ug phase 2)
Our patches follow upstream's Apache-2.0 licence: removed the `SPDX-License-Identifier` line (MPL-2.0 on SwiftEquality.kt and the
VDS*/TaskFailureLogging tests; LGPL-3.0-only on the two CompilerGap test files) from every file our patches added.
`swift test`: 0 failures; JVM run 267 tests, 267 passed.
