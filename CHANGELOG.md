# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- When `--cover-footer-line` is omitted, render the `--contributor` value (if any) as a "Compiled by:" credit on the inner cover.
- Bundle IBM Plex Sans and IBM Plex Serif with the EPUB so cover text and front matter render consistently across reading environments, regardless of host-installed fonts.
- Add a project-owned `swift-book-swift` Pygments lexer for Swift code highlighting, derived from the Highlight.js Swift grammar and registered for both Python and minted/PDF use.
- Add new `--save-tex` flag to `swift-book-pdf` to save the generated LaTeX source instead of compiling a PDF.
- Add new `--save-intermediates` flag to `swift-book-pdf` to save the build intermediates to a user-provided directory.
- Add new `--only-toc` flag to `swift-book-pdf` to generate only the table of contents.
- Add new `--only-chapter` flag to `swift-book-pdf` to generate a single chapter by DocC tag (`<doc:TheBasics>`) or file stem (`TheBasics`).
- Add Swift-DocC-Render-compatible word break opportunities to generated PDF inline code spans.
- Add `--code-font-size` to `swift-book-pdf` to adjust code block typography independently from the base paragraph font size.

### Changed
- Redesign generated EPUB cover artwork and rendered cover text for release and beta editions, with new templates, edition-specific colors, and adjusted version-label spacing and positioning.
- Redesign the EPUB inner cover with a new typographic layout that uses the bundled IBM Plex fonts, edition-specific accent colors, and a redesigned banner.
- Make the inner-cover banner unconditional and default its text to `RELEASE VERSION` or `BETA VERSION` based on the resolved edition; `--cover-banner-text` now overrides the label and `--cover-banner-color` defaults to the edition's accent color.
- Refresh the trademark wording in the generated notices page and acknowledge the bundled IBM Plex fonts under the SIL Open Font License 1.1, including the full OFL text.
- Render Swift code blocks in generated PDF and EPUB output with the new `swift-book-swift` lexer for syntax highlighting that more closely matches Swift Book examples and Highlight.js behavior.
- Add syntax colors for inserted and deleted code tokens in the generated PDF light and dark code styles.
- Add Highlight.js attribution and BSD 3-Clause license text to the third-party notices.
- Apply Swift-DocC-Render's Swift grammar overrides when highlighting Swift code.
- Align generated PDF LaTeX colors with Swift-DocC-Render CSS color tokens for page backgrounds, chapter heroes, links, tables, code blocks, and aside notes.
- Change the default paragraph font size from 9.0pt to 9.5625pt to match Swift-DocC-Render's default body font size.
- Rework generated PDF chapter heroes, body text, headings, and table-of-contents section headings to use Swift-DocC-Render-derived typography, line heights, and spacing.
- Rework generated PDF block spacing so paragraphs, headings, lists, asides, code listings, images, and tables use DocC-style top-margin ownership instead of implicit LaTeX spacing.
- Render generated PDF code listings with DocC-style listing boxes, padding, borders, and code typography.
- Redesign generated PDF aside notes with DocC-style padding, label spacing, text color, left-border rendering, and breakable-page behavior.
- Refine generated PDF aside note borders so the left accent follows the rounded box corners instead of drawing as a square-edged rule.
- Rework generated PDF unordered, ordered, and term lists to use DocC-style list spacing, indentation, and nested paragraph rendering.
- Rework generated PDF tables to use DocC-style cell padding, borders, body typography, and measured column widths instead of the previous stretched table layout.
- Rework generated PDF table-of-contents chapter links to use DocC-style topic link blocks with aligned icons, subtitle indentation, and print page-reference leaders.
- Align generated PDF inline image spacing with DocC content-node spacing and surrounding block-state handling.
- Improve handling of special characters in generated PDF code blocks and inline text with PUA escapes.
- Adjust the generated PDF LaTeX template geometry so guttered body content aligns more closely with header and footer text at the outer page edge.
- Align generated PDF no-gutter horizontal content margins with Swift-DocC-Render's full-width container padding instead of using paper-size-specific LaTeX margins.
- Default generated PDF digital-mode output to no book gutter while preserving the guttered default for print-mode output.

### Fixed
- Fix an issue where the header text in the generated PDF document could be misaligned between odd and even pages.
- Fix an issue where Swift property scopes and unknown Highlight.js scopes could receive unsupported token styling instead of falling back to normal code text.
- Fix an issue where multiline string escaped-newline continuations in Swift code could be highlighted differently from Swift-DocC-Render in generated HTML and Pygments tokens.
- Fix an issue where generated PDF links with URL fragments could fail LaTeX compilation.
- Fix an issue where generated PDF code listings could be missing a double pipe (||) because of an unintended formatting escape.

### Removed
- Remove support for Python v3.10. Update minimum Python version requirement to 3.11.
- Remove the bundled `Swift_logo_color_epub.png` asset, which is no longer referenced by the new SVG-based cover layout.
- Remove the Swift logo from the header and footer of the generated PDF document, and remove the related `swift-logo` asset directory.

### Security
- Update pillow (`12.2.0` to `13.0.0`).
- Update virtualenv (`21.2.0` to `21.14.13`).

### Internal
- Reorganize the package into shared `core`, `cli`, `pdf`, and `epub` modules, with PDF and EPUB builders owning their backend-specific CLI, config, rendering, packaging, and asset code.
- Split the PDF LaTeX backend into focused modules for engine orchestration, dependency checks, font resolution, preamble templates, rendering, styling, and document assembly.
- Split EPUB generation into focused cover, rendering, structure, package, and templating modules, including Jinja2-backed OPF, NCX, navigation, and notices templates.
- Centralize bundled asset paths and move covers, fonts, icons, notices, and Swift logo assets into domain-specific asset directories.
- Expand focused test coverage for CLI wiring, PDF config and engine behavior, LaTeX font handling, EPUB package generation, cover variants, notices, Markdown transforms, and rendered output.
- Add Swift lexer fixture coverage for attributes, availability annotations, declarations, keywords, numbers, operators, ownership modifiers, regex literals, strings, SwiftUI snippets, tuples, and type definitions.
- Add Swift-DocC-Render-derived tests for custom Swift grammar overrides and syntax-highlighting behavior.
- Add an external Swift Book corpus parity test against Swift-DocC-Render's pinned Highlight.js version and custom Swift grammar override in CI.
- Update Python version in testing workflows.

## [2.6.0] - 2026-04-22
### Added
- Add new `--base-cover-image` option to `swift-book-epub` to let EPUB builds use a provided cover template image instead of deriving one from the version string and the bundled assets.
- Add new `--cover-banner-text` and `--cover-banner-color` options to `swift-book-epub` to add a custom banner to the inner cover, with automatic `Beta` banner support for beta editions.
- Add new `--publication-identifier-seed` option to `swift-book-epub` to override the pre-hash seed used when deriving the EPUB publication identifier.

### Changed
- Redesign the generated EPUB inner cover to use SVG-based layout and typography, improving cover composition, accessibility text, and support for optional footer lines and banners presented in the outer cover.
- Normalize EPUB aside and grammar block spacing to use relative `em`-based sizing for more consistent scaling across reading environments.

### Fixed
- Fix an issue where inline code spans that resemble Markdown links could be rendered as placeholder tokens in generated EPUB output.
- Fix an issue where generated EPUB package metadata did not mark the SVG-based cover document with the required `svg` property.
- Fix an issue where generated EPUB part title pages were positioned with a hardcoded top margin instead of being vertically centered within the page.

## [2.5.2] - 2026-04-13
### Fixed
- Fix an issue where double hyphens in generated EPUB prose were not converted to en dashes.

### Security
- Update pillow (`12.1.1` to `12.2.0`) to resolve [FITS GZIP decompression bomb in Pillow](https://github.com/ekassos/swift-book-pdf/security/dependabot/6).
- Update pytest (`9.0.2` to `9.0.3`) to resolve [pytest has vulnerable tmpdir handling](https://github.com/ekassos/swift-book-pdf/security/dependabot/7).

## [2.5.1] - 2026-04-12
### Fixed
- Fix an issue where PDF editions could be missing the bundled Swift logo assets.
- Fix an issue where the Apache License text in the generated Acknowledgments chapter could be rendered with the wrong text color in dark mode.
- Fix an issue where asterisks in the Apache License text were incorrectly rendered in math mode in the generated Acknowledgments chapter.

## [2.5.0] - 2026-04-11
### Added
- Add new `--override-version` option to `swift-book-pdf`.
- Require PDF and EPUB builds to resolve the Swift version either from the table of contents or from an explicit override.

### Fixed
- Fix an issue where generated `Summary of the Grammar` output could be missing explicit line breaks between grammar rules.
- Fix an issue where the generated Acknowledgments chapter may be missing the `swift-docc-render` copyright notice.
- Fix an issue where the Apache License text in the generated Acknowledgments chapter could be rendered with the wrong text color in dark mode.
- Fix an issue where percent signs in code blocks could be escaped incorrectly in generated PDF versions.

### Internal
- Add `.git-blame-ignore-revs` file to hide the repository-wide Ruff linting commit from `git blame`.

## [2.4.1] - 2026-04-10
### Fixed
- Fix an issue where the generated Acknowledgments chapter may be missing the `swift-docc-render` NOTICE content.

## [2.4.0] - 2026-04-10
### Added
- Add generated Acknowledgments chapter to PDF builds.
- Add `--dangerously-skip-legal-notices` flag to skip the generating the legal notices chapter. Omitting these notices may result in missing attribution, licensing, trademark, and non-affiliation disclosures that could be required for lawful redistribution. Do not distribute or publish this output unless you have independently verified that all applicable legal obligations remain satisfied.

### Changed
- Make the chapter icon in the generated PDF table of contents scale with the configured font size.
- Improve line wrapping in generated PDF code blocks by adding more break opportunities and scaling continuation indentation with the configured code font size.
- Reorganize the Acknowledgments chapter and expand its attribution details.

### Fixed
- Fix an issue where `_?_` in grammar notes could be rendered incorrectly in generated PDF output.

### Internal
- Move the package source tree into `src/swift_book_pdf` and adopt the `src` layout for local development and packaging.

## [2.3.1] - 2026-04-04
### Fixed
- Fix an issue where `Summary of the Grammar` generation could fall out of sync with the latest upstream `swift-book` repo after the summary build logic moved from `bin/publish-book` to `bin/generate-grammar`.

## [2.3.0] - 2026-04-01
### Added
- Add new `--ibooks-version` option to `swift-book-epub` to write Apple Books version metadata as `<meta property="ibooks:version">…</meta>` in the generated OPF package document.
- Include the full text of the Apache License 2.0 (with Runtime Library Exception) in the EPUB notices page.
- Add automatic detection of the original `swift-book` copyright year range and include it in the generated EPUB notices page when available.
- Add a non-affiliation disclaimer to the generated EPUB notices page stating that the edition is not published by, endorsed by, or affiliated with Apple Inc. or the Swift.org open source project.

### Changed
- Expand the generated EPUB notices page to clarify derivative-work attribution for editions produced with _swift-book-pdf_, including original-work credit to Apple Inc. and the Swift project authors.

### Fixed
- Fix an issue where line numbers in code blocks were not scaling properly at larger font sizes in the generated EPUB file.

### Internal
- Update 2.2.0 release date to 2026-03-31 in CHANGELOG.md.

## [2.2.0] - 2026-03-31
### Added
- Add new `swift-book-epub` CLI command to convert the DocC source for _The Swift Programming Language_ book into an EPUB file. The generated EPUB file follows the rendering style used by Apple Books for [TSPL publications up to Swift 5.7](https://books.apple.com/us/book/the-swift-programming-language-swift-5-7/id881256329) and retains all internal references and external links.
- Add new `--export-cover-image` / `-e` flag to save the generated cover image as a separate PNG file in the output directory when generating an EPUB file.
- Add new `--cover-footer-line` option to include a custom line of text in the cover image footer when generating an EPUB file.
- Add new `--override-version` option to override the version number when generating an EPUB file. Include "beta" for beta versions. If not provided, the version will be determined by parsing the table of contents.
- Add new `--publisher` option to include publisher metadata in the generated EPUB file.
- Add new `--contributor` option to include contributor metadata in the generated EPUB file.
- Add `--source-ref` and `--source-sha` options to build from a specific `swift-book` tag, branch, ref, or commit without manually preparing a local checkout.

### Changed
- Update ordering of CLI options in help message for better discoverability.

### Internal
- Add `pillow` dependency for image processing during EPUB generation.
- Add `pytest` development dependency.
- Add initial tests for CLI commands and options.
- Add testing step in `python.yml` to run the CLI tests.
- Update `pygments` (`2.19.2` -> `2.20.0`) to resolve [Pygments has Regular Expression Denial of Service (ReDoS) due to Inefficient Regex for GUID Matching](https://github.com/ekassos/swift-book-pdf/security/dependabot/5).
- Update `uv` (`0.10.12` -> `0.11.2`).

## [2.1.0] - 2026-03-23
### Added
- Add `swift-book-pdf` CLI alias for `swift_book_pdf`.
- Add `latexminted` version check to ensure compatibility with `minted.sty` versions older than 3.8.0.
- Detect missing LaTeX packages before typesetting and surface clearer package-specific errors during PDF generation.
- Add `--font-size` option to scale the PDF typography from a custom base paragraph font size.
- Generate `SummaryOfTheGrammar` during PDF assembly when the upstream `swift-book` repo no longer ships the chapter as a committed Markdown file, using `bin/publish-book` metadata and `bin/extract_grammar.awk` with a built-in fallback.

### Changed
- Make code and aside boxes breakable to support larger font sizes, while keeping short boxes intact by moving them to the next page when possible and only splitting boxes that are longer than a page.
- Switch to `uv` for dependency management.
- Update dependencies:
  - Update `pygments` (`2.9.0` -> `2.19.2`)
  - Update `tqdm` (`4.67.1` -> `4.67.3`)
  - Update `pydantic` (`2.10.6` -> `2.12.5`)
  - Update `click` (`8.1.8` -> `8.3.1`)
  - Update `latexminted` (`0.5.0` -> `0.6.0` for Python < 3.14, `0.7.1` for Python >= 3.14)
  - Update `filelock` (`3.20.1` -> `3.25.2`)
  - Update `pre-commit` (`4.1.0` -> `4.5.1`)

### Fixed
- Fix an issue where a chapter may appear multiple times in the generated PDF when the Markdown file for the subsequent chapter is missing.
- Escape literal dollar signs in paragraph text so generated LaTeX does not enter math mode and fail on currency amounts like `$1.23`.
- Fix an issue where `Summary of the Grammar` could be missing from the generated PDF when upstream generates it only during publication.

## [2.0.1] - 2026-01-13
### Security
- Update `virtualenv` (`20.35.4` -> `20.36.1`) to resolve [virtualenv Has TOCTOU Vulnerabilities in Directory Creation](https://github.com/ekassos/swift-book-pdf/security/dependabot/2). ([#51](https://github.com/ekassos/swift-book-pdf/pull/51))
- Update `filelock` (`3.20.1` -> `3.20.3`) to resolve [filelock Time-of-Check-Time-of-Use (TOCTOU) Symlink Vulnerability in SoftFileLock](https://github.com/ekassos/swift-book-pdf/security/dependabot/52). ([#49](https://github.com/ekassos/swift-book-pdf/pull/52))

## [2.0.0] - 2025-12-30
### Removed
- Remove support for Python v3.9. Update minimum Python version requirement to 3.10.

### Security
- Update `filelock` (`3.19.1` -> `3.20.1`) to resolve [filelock has a TOCTOU race condition which allows symlink attacks during lock file creation](https://github.com/ekassos/swift-book-pdf/security/dependabot/1). ([#49](https://github.com/ekassos/swift-book-pdf/pull/49))

### Changed
- Update dependencies:
  - Update `pygments` (`2.19.1` -> `2.19.2`)
  - Update `pydantic` (`2.10.6` -> `2.12.5`)
  - Update `click` (`8.1.8` -> `8.3.1`)
  - Update `latexminted` (`0.5.0` -> `0.5.1`)
  - Update `pre-commit` (`4.1.0` -> `4.5.1`)
- Use `click`’s own `click.version_option` option for more intuitive versioning info. ([#38](https://github.com/ekassos/swift-book-pdf/pull/38))
- Remove direct instructions from README and redirects to Wiki guides for more detailed information, including the new Customization page. ([#41](https://github.com/ekassos/swift-book-pdf/pull/41))

### Added
- Add dark mode chapter icon acknowledgement to README. ([#42](https://github.com/ekassos/swift-book-pdf/pull/42))

### Fixed
- Fix anchors for removed sections in README. ([#43](https://github.com/ekassos/swift-book-pdf/pull/43))

## [1.4.1] - 2025-08-17

### Changed
- Use `shutil.move` instead of `os.replace` to support saving files in a different partition from the one the temporary directory gets created in. ([#47](https://github.com/ekassos/swift-book-pdf/pull/47))

## [1.4.0] - 2025-04-05

### Added
- Add new `--dark` flag to enable rendering in dark mode. ([#33](https://github.com/ekassos/swift-book-pdf/pull/33))
- Add new `--input-path`/`-i` option to use local copy of the swift-book repo. ([#34](https://github.com/ekassos/swift-book-pdf/pull/34))
- Add a new detection mechanism for the minted requiring shell escape by typesetting a simple document containing a minted box. ([#35](https://github.com/ekassos/swift-book-pdf/pull/35))
- Add new `--gutter/--no-gutter` option to control whether the typeset document has a book gutter and different layout for left/right pages. ([#36](https://github.com/ekassos/swift-book-pdf/pull/36))

### Fixed
- Fix an issue where some 2024 TeX Live installations may not be able to typeset TSPL because minted still requires the `-shell-escape` option. ([#35](https://github.com/ekassos/swift-book-pdf/pull/35))

### Internal
- Change regular expression used for detecting URLs in Markdown that may have caused exponential backtracking on strings starting with '[\](http://' and containing many repetitions of '!'. ([#32](https://github.com/ekassos/swift-book-pdf/pull/32))

## [1.3.0] - 2025-03-23

### Added
- Add more accurate font checking mechanism by testing whether each font is accessible to package `fontspec` through a quick LaTeX typeset. ([#27](https://github.com/ekassos/swift-book-pdf/pull/27))
- Add support for specifying multiple Unicode fallback fonts through the `--unicode` CLI option. ([#28](https://github.com/ekassos/swift-book-pdf/pull/28))

### Fixed
- Fix an issue where the minted package could not shell escape in systems running MiKTeX. ([#18](https://github.com/ekassos/swift-book-pdf/pull/18))
- Fix an issue where internal references might not populate properly in Windows systems. ([#19](https://github.com/ekassos/swift-book-pdf/pull/19))
- Fix an issue where logs might not render properly because of an incorrect encoding issue, causing the entire typesetting process to fail. ([#20](https://github.com/ekassos/swift-book-pdf/pull/20))
- Fix an issue where image paths passed to LaTeX were not following the Unix style in Windows systems. ([#21](https://github.com/ekassos/swift-book-pdf/pull/21))
- Fix an issue where the output file could not be saved by overwriting an existing file in Windows systems. ([#22](https://github.com/ekassos/swift-book-pdf/pull/22))
- Fix an issue where an accepted Unicode font may not support all required glyphs. ([#23](https://github.com/ekassos/swift-book-pdf/pull/23))
- Fix an issue where the LaTeX typesetting process may continue even after a font error is raised. ([#24](https://github.com/ekassos/swift-book-pdf/pull/24))
- Fix an issue where fonts names may be incorrectly recognized as available to LuaTeX because of partial name matches. ([#25](https://github.com/ekassos/swift-book-pdf/pull/25))
- Fix an issue where some reference-style Markdown links may be missing from the LaTeX document. ([#26](https://github.com/ekassos/swift-book-pdf/pull/26)) ([#29](https://github.com/ekassos/swift-book-pdf/pull/29))

### Changed
- When rendering unsupported characters, fall through all available fonts in case the character is supported by one of the other available fonts. ([#17](https://github.com/ekassos/swift-book-pdf/pull/17))
- Change the order in which default fonts in the Mono Fonts category are checked for availability to LuaTeX. Courier New is now the final default font option checked, as it provides extremely thin glyphs. ([#25](https://github.com/ekassos/swift-book-pdf/pull/25))

### Internal
- Replace `wrap_emoji_string` and `detect_non_latin`/`wrap_non_latin` processing pipelines with `luaotfload` font fallbacks. ([#17](https://github.com/ekassos/swift-book-pdf/pull/17))
- Add new `override_characters` function for characters requiring special handling before typesetting. Previously handled within `wrap_non_latin`. ([#17](https://github.com/ekassos/swift-book-pdf/pull/17))
- Remove `emoji` dependency. ([#17](https://github.com/ekassos/swift-book-pdf/pull/17))
- Add `latexminted` package dependency to ensure that `minted` v3 can run correctly on all systems. ([#30](https://github.com/ekassos/swift-book-pdf/pull/30))
- Only use shell escape when using an unsupported system (TeX Live \< 2024 or MiKTeX). ([#30](https://github.com/ekassos/swift-book-pdf/pull/30))

## [1.2.0] - 2025-03-15

### Added

- Add more default font options, organized in five font categories. swift-book-pdf will typeset TSPL in any system where LuaTeX has access to at least one font in each font category. ([#12](https://github.com/ekassos/swift-book-pdf/pull/12))
- Add option to use custom fonts. ([#13](https://github.com/ekassos/swift-book-pdf/pull/13))
- Add error reporting when a font (custom or default) does not support a typeset character based on the assigned font category. ([#13](https://github.com/ekassos/swift-book-pdf/pull/13))
- Add `--version` CLI option. ([#13](https://github.com/ekassos/swift-book-pdf/pull/13))
- Add Github issue template for font issue reporting. ([#14](https://github.com/ekassos/swift-book-pdf/pull/14))

## [1.1.0] - 2025-03-13

### Added

- Add CLI `--paper` option to generate book in letter, legal, or A4 paper sizes. ([#7](https://github.com/ekassos/swift-book-pdf/pull/7))

### Changed

- Changed the footer's bottom margin to mirror the header's top margin. ([#7](https://github.com/ekassos/swift-book-pdf/pull/7))

## [1.0.2] - 2025-03-12

### Added

- Add check that all fonts used by `fontspec` while typesetting are accessible by LuaTeX before creating the LaTeX or PDF documents. ([#4](https://github.com/ekassos/swift-book-pdf/pull/4))
- _Docs:_ Add fonts required by `fontspec` in Requirements section. ([#4](https://github.com/ekassos/swift-book-pdf/pull/4))
- _Docs:_ Add details about making fonts known to LuaTeX. ([#4](https://github.com/ekassos/swift-book-pdf/pull/4))
- _Docs:_ Add changelog. ([#6](https://github.com/ekassos/swift-book-pdf/pull/6))

### Changed

- Streamline console logging and reduce redundant logs at the default logging level. ([#5](https://github.com/ekassos/swift-book-pdf/pull/5))

## [1.0.1] - 2025-03-11

### Fixed
- Fix an issue where external URLs were not being rendered as footnotes in print mode. ([#1](https://github.com/ekassos/swift-book-pdf/pull/1))

## [1.0.0] - 2025-03-11

### Added

- Initial release.
- Convert the DocC source for _The Swift Programming Language_ book into a print-ready PDF document.
- The final document follows the DocC rendering style and retains all internal references and external links.
- Generate a PDF version of the _The Swift Programming Language_ book, perfect for offline browsing or printing.
- Choose from one of two rendering modes: digital and print.
- Best for browsing _The Swift Programming Language_ book as a PDF, the `digital` mode renders internal references and external links in blue hyperlinks.
- Best for reading through _The Swift Programming Language_ book in print, the `print` mode includes page numbers for all internal references and complete URLs in footnotes for external links.
- Both modes follow the DocC rendering style used in [docs.swift.org](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/), including code highlighting.


[unreleased]: https://github.com/ekassos/swift-book-pdf/compare/v2.6.0...HEAD
[2.6.0]: https://github.com/ekassos/swift-book-pdf/compare/v2.5.2...v2.6.0
[2.5.2]: https://github.com/ekassos/swift-book-pdf/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/ekassos/swift-book-pdf/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/ekassos/swift-book-pdf/compare/v2.4.1...v2.5.0
[2.4.1]: https://github.com/ekassos/swift-book-pdf/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/ekassos/swift-book-pdf/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/ekassos/swift-book-pdf/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/ekassos/swift-book-pdf/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/ekassos/swift-book-pdf/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/ekassos/swift-book-pdf/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/ekassos/swift-book-pdf/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/ekassos/swift-book-pdf/compare/v1.4.1...v2.0.0
[1.4.1]: https://github.com/ekassos/swift-book-pdf/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/ekassos/swift-book-pdf/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/ekassos/swift-book-pdf/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/ekassos/swift-book-pdf/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ekassos/swift-book-pdf/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/ekassos/swift-book-pdf/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/ekassos/swift-book-pdf/compare/v1.0...v1.0.1
[1.0.0]: https://github.com/ekassos/swift-book-pdf/releases/tag/v1.0
