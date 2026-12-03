# Clinical editor extensions: feedback

This repository collects questions, bug reports and ideas for two editor extensions for statistical programmers in clinical research. They are meant for the VS Code Marketplace and Open VSX, which other editors install from; editors other than VS Code have not been tested.

| Extension | What it does |
|---|---|
| **XPT and Dataset-JSON Viewer** (`yanmingyu92.xpt-dataset-json-viewer`) | Opens SAS transport (XPT) and CDISC Dataset-JSON files in the editor as a grid you can filter and sort, and checks them against a Define-XML in the same folder and against the project's own ADaM and SDTM cross-domain rules. The checks are an aid to review, not the CDISC conformance rules, and do not replace a conformance validator. It reads datasets and does not edit them. |
| **Statistical Program Navigator** (`yanmingyu92.statistical-program-navigator`) | Reads programs written in the SAS language (`.sas` files) without running them: highlighting, diagnostics, outline, go to definition, macro expansion preview and dataset lineage across programs. Static analysis only: the preview expands only what is constant, and macros defined outside the workspace are reported as not defined. |

## How to give feedback

- **Bug or question:** open an [issue](../../issues). Say which extension, its version, your editor and its version, and your operating system.
- **Idea or general discussion:** use [Discussions](../../discussions) if enabled, or an issue.

**Do not attach clinical trial data, subject-level data or anything that identifies a person.** If a problem needs a file to reproduce, make a small synthetic one, or describe the file's structure instead.

## What these extensions are not

They help you read and check files. They do not produce datasets or submission packages. A check without findings does not mean a dataset is correct, compliant or ready to submit; you remain responsible for checking your datasets and programs.

SAS is a registered trademark of SAS Institute Inc. These extensions are independent and not affiliated with or endorsed by SAS Institute Inc.

## Licence

Apache-2.0.
