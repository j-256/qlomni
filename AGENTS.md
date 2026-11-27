# AGENTS.md

For installation, preview design, and contributor workflows, see the [README](README.md), [design guide](DESIGN.md), and [contributor guide](CONTRIBUTING.md).

## Adding a new format

Check which plist entries the format needs, add a fixture and assertion, and regenerate the supported list.

1. **`QLOmni/QLOmni/Info.plist`** – add a declaration if the suffix needs a type or a fallback. Export a project-owned `user.*` identifier or import the existing identifier (e.g. `net.daringfireball.markdown`, `org.iso.sql`). Prefer `public.plain-text` as the sole parent of a new text UTI. Keep `public.xml` out of a custom type's parent list because it broke the WSDL preview. Test other candidate parents in Finder before adopting them. [Choosing a type declaration](DESIGN.md#choosing-a-type-declaration) · [XML conformance tests](DESIGN.md#xml-conformance)
2. **`QLOmniExtension/Info.plist`** – add to `QLSupportedContentTypes` only when QLOmni needs to render the type itself. YAML needs a direct claim. The `public.data` and `public.content` claims handle files tagged directly with those broad types. To check an existing claim, remove it in a test build, run `make install`, and preview the fixture in Finder. A working preview without the claim means the entry can be removed on the tested configuration. [Preview paths](DESIGN.md#how-a-file-reaches-quick-look) · [Wildcard claims](DESIGN.md#wildcard-claims)
3. **`integration/fixtures/sample.<ext>`** – a small, real-shape fixture.
4. **`integration/run.sh`** – `assert_strict` if no other declarer is expected to compete (the `user.*` case is almost always strict); `assert_lenient` if Xcode / CoreTypes / etc. may legitimately also claim the extension. Mechanically: `assert_strict` fails unless `mdls` reports the exact UTI we declared; `assert_lenient` fails only if the resolved UTI is `dyn.*` (synthetic / unrouted) and otherwise accepts whichever declarer won, reporting the winner. Picking strict when a competing declarer exists makes the test flaky on machines that have the competitor installed; picking lenient when nobody competes silently masks a regression where our declaration stops registering.
5. **`make supported`** – regenerate `SUPPORTED.md`. `make test` runs a drift check, so skipping this fails the next test run.

Optional:

- **README.md** – only if the format is interesting enough to call out in the "What it fixes" highlights. Routine additions live in `SUPPORTED.md` only.
- **`tools/gen-supported.sh`** – only if step 2 added a UTI to `QLSupportedContentTypes` that *isn't* declared in the host plist (`QLOmni/QLOmni/Info.plist`, the file from step 1) and its filename extensions belong in `SUPPORTED.md`. Extend `supplemental_map()` with the UTI and extension/description pair(s); `extract_supplemental()` checks the appex's `QLSupportedContentTypes` at generation time and only emits rows for UTIs actually present there, so the new entry surfaces automatically once you add the UTI to the appex plist (and disappears if you remove it).

## `qlmanage -p` is not headless

It opens a QuickLook panel (same effect as pressing spacebar in Finder). Stdout is informational at best, and the exit code is mostly useless: it's `0` whether QL renders successfully, declines to render, or falls back to a generic placeholder. The one observed exception is when a system display bundle crashes mid-render (e.g. `public.image` on a text file aborts with `SIGABRT` and propagates a non-zero exit), but that's a narrow signal and doesn't generalize to "rendered correctly." Treat success-or-failure of rendering as visible only on the on-screen panel; when you need a human eye, ask the user to spacebar-preview a fixture.

For headless checks of UTI dispatch, use `mdls -name kMDItemContentType -name kMDItemContentTypeTree <file>` and `lsregister -dump`. The project ships `tools/uti.swift` and `tools/mdls-summary.sh` as wrappers; `tools/uti.swift` queries Launch Services live, so prefer it right after a registration change.

To survey contention across every declared extension at once (rather than one-at-a-time), run `make audit-collisions`. It splits output into different-UTI conflicts (real divergence with another bundle) and same-UTI imports (we and they import the same identifier, no effective conflict). Useful before adding new declarations, and after macOS updates.

## Cache layers

Spotlight, Launch Services, and Quick Look cache state independently. After `make install`, `mdls` can lag behind Launch Services. The integration harness retries its metadata read. If the result differs from the expected UTI, repeat the observation and compare it with a live suffix lookup from `tools/uti.swift`. [Diagnosing a missing preview](DESIGN.md#diagnosing-a-missing-preview).

## Truncation cap

`PreviewRenderer.truncationLimit` sets a 1 MiB output cap for files the extension renders. Before raising it, generate fixtures of increasing sizes and have the user preview them in Finder to establish a comfortable maximum. The truncation tests in `QLOmniTests/PreviewRendererTests.swift` reference the constant directly. [How the extension renders text](DESIGN.md#how-the-extension-renders-text).

## Build warnings to know about

If `xcodebuild` reports that Copy Bundle Resources contains the target's Info.plist, check the `PBXFileSystemSynchronizedBuildFileExceptionSet` on that target. [Xcode target membership](DESIGN.md#xcode-target-membership).
