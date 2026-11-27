# QLOmni preview design

Finder uses its built-in text preview for most formats QLOmni supports. The host app registers filename extensions and describes how their types relate to plain text. The bundled Quick Look Preview Extension (`.appex`) reads files that need a renderer, including YAML, single-component dotfiles, and extensionless executables.

The Finder observations below come from macOS 26 (Tahoe) on Apple silicon. Other apps installed on a Mac can influence type assignment. For installation instructions and the generated format list, see the [README](README.md#install) and [supported extensions](SUPPORTED.md).

## How a file reaches Quick Look

Launch Services assigns a uniform type identifier (UTI) to a file. Its *concrete type* is the identifier assigned to that file. Its *conformance tree* includes the broader types it belongs to. For example, `user.env` conforms to `public.plain-text`, which in turn conforms to `public.text`. Quick Look uses the resolved type when it selects a preview.

| File | Concrete type on the test Mac | Preview path |
| --- | --- | --- |
| `sample.env` | `user.env` | The host declares the `env` suffix as plain text. The system text preview displays it. |
| `.env` or an extensionless text file without execute permission | `public.data` | The file has no suffix. QLOmni's extension claims the assigned type and inspects the bytes. |
| An executable script with no extension | `public.unix-executable` | QLOmni claims this type directly. The same claim can deliver a compiled binary. |
| `compose.yaml` | `public.yaml` | The type conforms to `public.text`. QLOmni claims YAML directly so the extension can render it. |
| A file with an unregistered suffix | A generated `dyn.*` type | QLOmni needs a declaration for that suffix before it can supply a text preview for the format. |
| `sample.ts` | `public.mpeg-2-transport-stream` | The system selects its movie preview, even for TypeScript source. |
| `sample.tsx` | `com.microsoft.typescript` | The TypeScript type conforms to `public.plain-text`, so Finder previews the source as text. |

The host plist maps suffixes to types. The extension plist lists the types the Swift provider handles in `QLSupportedContentTypes`. A format can need both entries. QLOmni imports `public.toml` so the type is available on Macs without another declarer, and the extension claims it to render TOML. For YAML, CSS, and NDJSON, macOS supplies the type and QLOmni supplies the renderer. INI uses both an import and an extension claim. [Host declarations](QLOmni/QLOmni/Info.plist) · [Extension claims](QLOmniExtension/Info.plist)

<a name="how-wildcard-uti-claims-actually-dispatch"></a>

### Wildcard claims

Launch Services marks broad types such as `public.data` and `public.content` as wildcards. QLOmni claims both. In the routing tests, Quick Look called the extension for a file tagged directly as `public.data`. A file with an unknown suffix also had `public.data` *in its conformance tree*, but its concrete type was `dyn.*` and the wildcard claim never received the file. CSS showed the same distinction for a named type. It reached QLOmni through the explicit `public.css` claim.

The leading dot in `.env` marks a hidden file. Adding a basename, as in `sample.env`, gives Launch Services a suffix to look up and allows the host declaration to take effect. Apple documents how an extension claims supported types. The wildcard matching behavior above is a project observation. [Apple's Quick Look UI documentation](https://developer.apple.com/documentation/quicklookui/)

## Choosing a type declaration

Use a fallback import when the app that declares a format might be absent. Put its existing identifier and conformance in `UTImportedTypeDeclarations`. Markdown uses `net.daringfireball.markdown`. Dropbox ignore rules use `com.getdropbox.dropbox.dropboxignore`, whose parents are `public.data` and `public.content`. For a file such as `rules.dropboxignore`, QLOmni needs an extension claim as well as the fallback import. An owner's exported declaration takes precedence over an import of the *same identifier*. [Apple's guide to declaring types](https://developer.apple.com/documentation/uniformtypeidentifiers/defining-file-and-data-types-for-your-app)

For formats without an established identifier, QLOmni uses `UTExportedTypeDeclarations` and the project's `user.*` naming convention. Apple reserves prefixes including `public`, `dyn`, and `com.apple`. Start a text format with `public.plain-text` as its parent. Test additional parents in Finder because they can change the preview that Quick Look selects. [XML conformance tests](#xml-conformance) · [Format contribution checklist](AGENTS.md#adding-a-new-format)

### Competing declarations

Two apps can also associate the same *suffix* with different identifiers. The winner can change the Finder kind, the preview, or both.

- **Google Apps Script (`.gs`).** QLOmni exports `user.gs`. With Xcode installed, Launch Services selected Xcode's `org.khronos.glsl.geometry-shader`. Both types lead to `public.plain-text`, so a script still previews as text under the geometry shader kind.
- **TypeScript (`.ts`).** QLOmni imports `com.microsoft.typescript` for this suffix. On the test Mac, Launch Services selected CoreTypes' `public.mpeg-2-transport-stream`, so `.ts` source had no text preview. QLOmni supports text previews for `.tsx`. [System display bundles](#system-display-bundles)

For `.gs`, Xcode's registration carried the flags `apple-internal imported trusted` and QLOmni's carried `exported trusted`. The result suggests an Apple-internal claim can outrank a third-party export for a shared suffix. How Launch Services breaks ties between equally flagged registrations remains unknown.

Run `make audit-collisions` to see which bundles claim each suffix on your Mac. The audit lists competing identifiers separately from declarations of the same identifier. A competing identifier makes the audit script exit with status 1. Use `./tools/uti.swift gs` to see which type Launch Services selected. [Collision audit](tools/audit-collisions.sh)

### Environment-variant suffixes

Launch Services looks up the suffix after the last dot. A declaration for `production` covers both `.env.production` and `database.yml.production`. In `.env.production.local`, `local` wins. Any number of preceding dots works the same way. For `.env.integration.stg`, QLOmni would need a declaration for `stg` that also applied to *every other* file ending in `.stg`.

QLOmni declares `.example`, `.sample`, `.local`, `.development`, `.dev`, `.production`, `.prod`, `.staging`, and `.test` as plain text. The suffix describes the role of a config file without promising a particular language. Backup and temporary suffixes such as `.bak`, `.orig`, and `.tmp` can just as easily contain binary data. Less common markers such as `.stg`, `.uat`, or `.disabled` can be added to a private source build if they reliably identify text in that environment. [Building with extra extensions](README.md#building-with-extra-extensions)

### Default editors

Declaring a type also gives users a stable identifier for choosing a default editor. For example, a user can assign an editor to `user.gemspec`. `CFBundleDocumentTypes` records which types an app can open, while a UTI declaration defines the type and its parents. Installing an editor that lists an extension under Open With can therefore still leave that extension with a dynamic type.

In tests, `LSSetDefaultRoleHandlerForContentType`, the Launch Services call used by `duti`, returned `-50` for a synthetic `dyn.*` type and for `public.data`. A named type made assignment possible. An app that already claimed the files at `Owner` rank kept its role until the user chose another default. Bare names such as `Dockerfile` and `.gitignore` still share the generic type, even when QLOmni can preview them.

## When text opens in the wrong preview

<a name="the-system-display-bundle-trap"></a>

### System display bundles

The `.ts` case involves two decisions. First, Launch Services assigns the video type. Next, Quick Look selects Apple's Movie display bundle. With TypeScript source, the log showed `com.apple.qldisplay.Movie` followed by `Falling back on Generic preview`. Adding the video UTI to QLOmni's extension claims still left Movie handling the request. A change to the Swift decoder cannot affect this path.

Other tests used a small text fixture with a custom UTI that conformed to the type under investigation. In each case, Quick Look sent the request to the system handler and QLOmni saw no request.

| Parent type | What the user saw |
| --- | --- |
| `public.movie`, `public.audio` | A generic preview. Audio and MPEG-2 transport stream showed thumbnails. QuickTime movie showed none. |
| `public.image` | An error banner and a thumbnail. The `qlmanage -p` process aborted with `SIGABRT`. |
| `com.adobe.pdf` | A generic icon. CoreGraphics also reported a PDF error. |
| `com.apple.iwork.pages.pages` | A generic icon with "Pages Document" metadata. The `pages.sffpages` subtype showed a thumbnail. |

Only the image test returned a nonzero exit status. A thumbnail and a successful process exit can accompany a failed preview. For content that matched its type, the Web bundle rendered HTML and the Text bundle rendered plain text.

### XML conformance

A WSDL file contains XML, so `public.xml` might seem like a useful parent for `user.wsdl`. On macOS 26.5, changing only the parents of that type changed the result for the same WSDL fixture.

| Parents in `UTTypeConformsTo` | Observed result |
| --- | --- |
| `public.plain-text` | The Text display bundle rendered the file. |
| `public.xml` alone, or alongside `public.plain-text` in either order | Quick Look called QLOmni's extension, rejected its reply with `Context size invalid in preview generation` (QuickLookPreviewErrors code 3), and fell back to Generic. |
| `public.json` alone | The preview succeeded. |
| `public.plain-text` with `public.yaml`, `public.toml`, or `public.html` | Each pairing rendered as text. |
| `public.html` alone | The Web display bundle rendered HTML. |

QLOmni consequently declares `user.wsdl` with `public.plain-text` as its sole parent. In the XML-parent case the reply size was already zero. Why Quick Look rejected that reply remains unknown. [WSDL fixture](integration/fixtures/sample.wsdl) · [Preview provider](QLOmniExtension/PreviewProvider.swift)

## How the extension renders text

Quick Look supplies a file URL to the sandboxed `PreviewProvider`. The provider builds a data-based `QLPreviewReply` with content type `.plainText`, encoding `.utf8`, and `contentSize: .zero`. Its data-creation closure calls `PreviewRenderer`. A fixed size of 800 by 600 produced the same context-size error seen in the XML experiment. [Preview provider](QLOmniExtension/PreviewProvider.swift) · [Apple's preview reply API](https://developer.apple.com/documentation/quicklookui/qlpreviewreply)

1. **Read a bounded prefix.** The renderer opens the supplied URL with `FileHandle`. It reads up to 1 MiB plus 16 bytes for decoding and probes one further byte to see whether the file continues. An empty file returns empty data.
2. **Check the byte order mark (BOM) first.** A UTF-8, UTF-16, or UTF-32 BOM selects the corresponding decoder. This lets UTF-16 and UTF-32 text contain NUL bytes. A malformed BOM-tagged payload causes a decoding error.
3. **Screen unmarked data for binary content.** In the first 8 KiB, a NUL byte or more than 30% unexpected control bytes causes the renderer to decline the preview. Tab, line feed, form feed, carriage return, and escape are allowed. Escape is significant in ISO-2022-JP.
4. **Decode and bound the reply.** For unmarked input, the renderer recognizes ISO-2022-JP escape sequences, then tries strict UTF-8, Foundation's non-lossy encoding detector, and a fallback list. That list starts with ISO-2022-JP and includes EUC-JP, Shift JIS, EUC-KR, GB 18030, Big5, GB 2312, Windows-1252, and MacRoman. A read that stops before EOF may trim a partial input character. The renderer returns at most 1 MiB of UTF-8, ending on a complete code point.

Read and decoding errors propagate through the reply closure to Quick Look. The binary check samples a prefix, and the size cap applies only to previews QLOmni renders. The renderer tests cover empty files, decoding failures, binary samples, and multibyte truncation. [Renderer](QLOmniExtension/PreviewRenderer.swift) · [Renderer tests](QLOmniTests/PreviewRendererTests.swift)

## Diagnosing a missing preview

From a source checkout, start with the failing file. For example, these commands inspect the YAML fixture, compare the live registrations for several suffixes, and show whether PluginKit has registered QLOmni's extension.

```sh
mdls -name kMDItemContentType -name kMDItemContentTypeTree integration/fixtures/sample.yaml
./tools/uti.swift yaml gs ts tsx
pluginkit -m -i dev.j-256.qlomni.QLOmniExtension
```

`mdls` reads Spotlight's metadata for a particular file. After installation, that cache can lag behind Launch Services. `uti.swift` asks Launch Services about a suffix directly. For bare names and dotfiles, inspect the actual file. To compare several files at once, pass their paths to the [metadata summary tool](tools/mdls-summary.sh).

With QLOmni installed and enabled, `make test-integration` checks PluginKit and the fixture types. Strict cases require the expected UTI. For suffixes another app may also declare, the lenient check reports the resolved UTI and accepts a different named type. [Integration assertions](integration/run.sh) · [Test workflow](CONTRIBUTING.md#running-tests)

To check rendering, select the fixture in Finder and press **Space**. `qlmanage -p` also opens a visible panel. To see which display bundle Quick Look selected, run this after the preview and look for `displayBundleID` or a fallback to Generic.

```sh
/usr/bin/log show --last 1m --info --debug --style compact \
  --predicate '(senderImagePath CONTAINS "QuickLook" OR process == "quicklookd") AND (eventMessage CONTAINS "displayBundleID" OR eventMessage CONTAINS "Falling back on Generic")'
```

<a name="stale-pluginkit-and-launch-services-entries"></a>

### Stale registrations

The integration harness looks for an enabled QLOmni entry in `pluginkit -m -p com.apple.quicklook.preview` before it reads any fixtures. An identifier lookup can turn up a build-directory copy even when the general listing omits QLOmni. To see which copies PluginKit knows about, list all matching versions and paths.

```sh
pluginkit -m -A -D -v -p com.apple.quicklook.preview -i dev.j-256.qlomni.QLOmniExtension
```

Compare the paths with `/Applications/QLOmni.app`. Old registrations can point into DerivedData, a build directory, or the Trash. From the checkout, `make purge-ls DRY_RUN=1` lists the proposed actions. If those paths explain the problem, `make purge-ls` unregisters matching QLOmni paths outside the live installation, re-registers the installed app if present, and resets Quick Look and its cache. [Cleanup target](Makefile) · [Installation checks](README.md#verify)

## Bundle layout

QLOmni uses a Preview Extension embedded in the host app. In tests on Tahoe, PluginKit discovered the `.appex` through `com.apple.quicklook.preview`. Launch Services reported `-10811` for the older QLStephen `.qlgenerator` in both ad hoc signed and unsigned trials. `qlmanage -m plugins` still listed Apple's bundled generators. The sandbox also blocked an attempt to run `/usr/bin/file` as QLStephen had done. QLOmni inspects the supplied file in process. [Extension entitlements](Support/QLOmniExtension.entitlements) · [Comparison with QLStephenSwift](COMPARISON.md)

### Xcode target membership

Xcode's file-system-synchronized groups discover files under each target's directory. The app and extension each supply a plist through `INFOPLIST_FILE` and use a `PBXFileSystemSynchronizedBuildFileExceptionSet` to exclude it from Copy Bundle Resources. If the build warns that Copy Bundle Resources contains the target's Info.plist, check the affected group's `membershipExceptions` after moving or adding files. [Xcode project](QLOmni.xcodeproj/project.pbxproj)
