# Clinical editor extensions: feedback

This repository collects questions, bug reports and ideas for two editor extensions for statistical programmers in clinical research. They work in VS Code, Cursor, Positron and other editors that install from the VS Code Marketplace or Open VSX.

| Extension | What it does |
|---|---|
| **XPT and Dataset-JSON Viewer** (`yanmingyu92.xpt-dataset-json-viewer`) | Opens SAS transport (XPT) and Dataset-JSON files in the editor, and checks them against a Define-XML in the same folder and against ADaM rules. |
| **Statistical Program Navigator** (`yanmingyu92.statistical-program-navigator`) | Reads statistical programs without running them: diagnostics, outline, go to definition, macro expansion preview and dataset lineage across programs. |

The extensions make no network calls and collect no usage data.

## How to give feedback

- **Bug or question:** open an [issue](../../issues). Say which extension, its version, your editor and its version, and your operating system.
- **Idea or general discussion:** use [Discussions](../../discussions) if enabled, or an issue.

**Do not attach clinical trial data, subject-level data or anything that identifies a person.** If a problem needs a file to reproduce, make a small synthetic one, or describe the file's structure instead.

## What these extensions are not

They help you read and check files. A check without findings does not mean a dataset or a package is correct, compliant or ready to submit: datasets are laid out following the regulator's published structure, and you remain responsible for checking them.

SAS is a registered trademark of SAS Institute Inc. These extensions are independent and not affiliated with or endorsed by SAS Institute Inc.

## Licence

Apache-2.0.
