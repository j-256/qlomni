# QLOmni

QLOmni adds plaintext previews to Finder for files that would otherwise show only an icon. Use Quick Look to read a `.gitignore`, inspect a YAML config, or check what an extensionless shell script does before running it.

## Install

Homebrew is the recommended way to install QLOmni. The app runs on Apple silicon and Intel Macs with macOS 12 (Monterey) or later.

```sh
brew install --cask j-256/tap/qlomni
```

### Try a preview

Open **QLOmni** once from Applications. In Finder, select a file such as [compose.yaml](tools/cover/compose.yaml) and press **Space**.

<img src="docs/screenshots/cover.png" width="560" alt="Quick Look preview of compose.yaml">

## What it fixes

- **Dotfiles and files without extensions** – `.gitignore`, `.bashrc`, `.env`, a notes file named `shopping-list`, or an executable shell script named `deploy`.
- **Configuration files** – `compose.yaml`, `Cargo.toml`, `settings.ini`, `.dropboxignore`, and variants such as `.env.production` and `docker-compose.yml.example`.
- **Source and markup** – Rust (`.rs`), Go (`.go`), TypeScript with JSX (`.tsx`), Terraform (`.tf`), and Markdown (`.md`).
- **Request and data files** – HTTP requests (`.http`), JSON Lines (`.jsonl`, `.ndjson`), and JSON with comments (`.jsonc`).

macOS already previews files such as `.sh`, `.log`, and `.diff`. QLOmni registers additional filename extensions so Finder can use its built-in text preview for them. Browse the [full list of declared extensions](SUPPORTED.md).

For files such as extensionless scripts and YAML, QLOmni renders the text itself. It reads UTF-8, recognizes UTF-16 and UTF-32 byte order marks, and supports legacy encodings such as Shift JIS, EUC-KR, GB 18030, and Windows-1252. It skips content it detects as binary. See [how a file reaches Quick Look](DESIGN.md#how-a-file-reaches-quick-look).

### Limitations

- **TypeScript `.ts` files.** macOS assigns the `.ts` suffix to MPEG-2 video and sends it to the movie previewer, even for TypeScript source. QLOmni can preview `.tsx` as text. [How macOS chooses the movie previewer](DESIGN.md#system-display-bundles).
- **Unrecognized suffixes.** Finder uses the part after the last dot to look up a file's type. For example, `.env.production.local` matches `.local`, while `.env.integration.stg` would need a declaration for `.stg`. You can [add a text extension to a local build](#building-with-extra-extensions).
- **Large files.** QLOmni's own renderer displays up to 1 MiB of UTF-8 text per preview. [How the extension renders text](DESIGN.md#how-the-extension-renders-text).

## Verify

If Finder still shows an icon, use Terminal to check whether macOS has registered the extension.

```sh
pluginkit -m -i dev.j-256.qlomni.QLOmniExtension
```

The output includes the installed version. A leading `+` means the extension is explicitly enabled.

```text
+    dev.j-256.qlomni.QLOmniExtension(1.15.0)
```

If the entry is missing, check that `QLOmni.app` is in Applications and open it once. If the entry starts with `-`, turn on QLOmni in your Mac's [Quick Look extension settings](https://support.apple.com/guide/mac-help/mtusr003/mac).

If only one file type fails to preview, inspect the type macOS assigned to the file. Replace `path/to/file` with its path.

```sh
mdls -name kMDItemContentType -name kMDItemContentTypeTree "path/to/file"
```

A type starting with `dyn.` means macOS generated an identifier for an unrecognized extension. Spotlight can show cached results just after installation. From a source checkout, `./tools/uti.swift yaml` queries Launch Services directly. If old builds still appear, `make purge-ls DRY_RUN=1` lists the registrations that `make purge-ls` would clean up. [Troubleshoot stale registrations](DESIGN.md#stale-registrations).

## Uninstall

For a Homebrew install, run `brew uninstall --cask qlomni`. For a manual install, move `QLOmni.app` from Applications to the Trash. Then refresh Quick Look's caches.

```sh
qlmanage -r
qlmanage -r cache
```

For a source install, run `make uninstall` in the checkout. It also unregisters QLOmni's build paths and restarts Finder.

## Other installation options

### Install from the release ZIP

1. Download the app ZIP and its matching `.sha256` file into the same folder from the [latest release](https://github.com/j-256/qlomni/releases/latest).
2. In that folder, run `shasum -a 256 -c QLOmni-*.zip.sha256` and look for `OK`.
3. Unzip the archive and drag `QLOmni.app` into Applications. The app is Developer ID signed, notarized by Apple, and stapled for offline verification.
4. Open QLOmni once, then [try a preview in Finder](#try-a-preview).

### Build from source

Install the full Xcode app, then build and register QLOmni from the checkout.

```sh
git clone https://github.com/j-256/qlomni.git
cd qlomni
make install
```

`make install` builds a universal, ad-hoc signed app, replaces `/Applications/QLOmni.app`, registers the extension, and refreshes Quick Look.

#### Building with extra extensions

To preview a text format specific to your team, create a file such as `~/Documents/qlomni-extras.txt` with one bare extension and description per line. Blank lines and lines beginning with `#` are ignored.

```text
sigil | Sigil package source
```

From the checkout, install the build with your extras.

```sh
make install EXTRA_EXTS="$HOME/Documents/qlomni-extras.txt"
```

The build adds these file types to the local app bundle. Running `make install` again without `EXTRA_EXTS` restores the shipped set.

## Contributing

To request support for a format, include the filename extension and the kind of text it contains when you [open an issue](https://github.com/j-256/qlomni/issues).

Run `make test` for the renderer, documentation, and release checks. After installing a source build, `make test-integration` checks how macOS identifies the fixture files. Use Finder to check what a preview displays. To regenerate the screenshot above, run `make capture-cover`. The [contributor guide](CONTRIBUTING.md) covers testing and releases.

## Acknowledgements

QLOmni was inspired by [QLStephen](https://github.com/whomwah/qlstephen). For differences in file coverage, rendering, and installation, see the [comparison with QLStephenSwift](COMPARISON.md).

## License

[MIT](LICENSE)
