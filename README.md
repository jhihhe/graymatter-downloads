# Graymatter desktop downloads

Maintained by @Jhihhe. Product pages and support: https://graymatter.store/apps/

This repository hosts official preview release assets. Application build sources remain in a separate private repository. These experimental Windows previews are free, unsigned and separate from planned paid releases. Interactive Windows 10/11 acceptance remains pending. If Windows blocks a preview, stop and report it without changing security settings.

Download the complete ZIP and its SHA-256 file from Releases. Extract all files before opening the app. Read the included README and preserve ThirdPartyNotices when sharing. Upstream authors and their terms remain intact; @Jhihhe is the first-party maintainer.

PDF processing is local. Start with disposable files, retain originals and check saved pages before delivery. Do not send private documents or license keys in support requests.

## Choose a preview for your task

| Task | Preview | Limits to check first |
| --- | --- | --- |
| Try to reduce several image-heavy PDFs toward the same file-size target | [Batch PDF Compressor for Windows](https://graymatter.store/apps/batch-pdf-compressor#windows-preview) | The current engine targets supported JPEG image pages. It can fail to reach a target; inspect output pages before using them. It is not an OCR tool or a promise of lossless compression. |
| Check whether a copied delivery folder matches its source and save a handoff report | [Folder Delivery Check for Windows](https://graymatter.store/apps/folder-delivery-check#windows-preview) | Compares regular files with SHA-256. Keep both folders stable. Skipped links, unreadable files or changes during a scan make verification incomplete. It is not a backup or repair tool. |

Both previews are self-contained Windows x64 ZIPs: extract the entire folder;
no separate Python or .NET installation is needed. They are experimental,
unsigned, free previews. Windows 10/11 interactive acceptance is still pending;
these downloads are not the licensed paid builds. You do not need to buy a
license to try them.

## Download and check the complete package

- [PDF preview 0.1.0 (3108ab08) — release files and setup notes](https://github.com/jhihhe/graymatter-downloads/releases/tag/pdf-windows-v0.1.0-preview.3108ab08)
- [Folder preview 0.1.1 (851730e8) — release files and setup notes](https://github.com/jhihhe/graymatter-downloads/releases/tag/folder-windows-v0.1.1-preview.851730e8)

Choose the named application ZIP under **Assets**, plus its matching
`.zip.sha256` file. GitHub's **Source code** archives are not the application.
Compare the ZIP's SHA-256 with the checksum file before extracting it. Keep the
whole extracted folder together, including `ThirdPartyNotices`, and read its
README before opening the EXE. A checksum checks file integrity; it does not
replace the pending Windows usability and compatibility checks.

## Start with a small task

For PDF compression, use disposable copies of a few image-heavy PDFs, select
an output folder and target size, and inspect the per-file results. Compare
saved pages with the originals, including small text and images. Keep the
originals if a target is not met or the output quality is unsuitable.

For a folder handoff, finish copying first, then choose the stable source and
delivery folders. Review differences and incomplete/skipped entries before
exporting HTML or JSON outside both input folders. An incomplete result does
not certify a successful copy. Reports include filenames and checksums; treat
them as private when they describe private work.

## Free task guides and feedback

- [Verify copied folders on Windows, including free alternatives](https://graymatter.store/guides/verify-copied-folders-windows.html?utm_source=github&utm_medium=readme&utm_campaign=windows-preview)
- [Check PDF file sizes locally in your browser](https://graymatter.store/tools/pdf-size-checker.html?utm_source=github&utm_medium=readme&utm_campaign=windows-preview)
- [PDF Windows preview feedback](https://graymatter.store/apps/support.html#windows-pdf-preview)
- [Folder Windows preview feedback](https://graymatter.store/apps/support.html#windows-preview)

Useful feedback includes your Windows version, the preview version, the task
you tried, the exact result or error, and what you currently use instead.
Share redacted descriptions or small samples you have permission to share;
do not send private folders, full reports, license keys or payment details.

[All apps and release status](https://graymatter.store/apps/?utm_source=github&utm_medium=readme&utm_campaign=windows-preview) · [Support](https://graymatter.store/apps/support.html)

