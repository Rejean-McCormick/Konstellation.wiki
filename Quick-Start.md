# Quick Start

> **December 7, 2026 update:** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification. See [C1 Private V11 Explorer](C1-Private-V11-Explorer). Dated evidence below retains its original scope.

## Goal

Use **one launcher**, select a Kristal in the interface, and explore its knowledge without changing its files.

## Requirements

- Windows and PowerShell for the provided `.cmd` launcher.
- Node.js **24.15 or newer** and npm.
- A Konstellation archive containing `Konstellation.cmd`, `package.json`, and `config/local-catalog.json`.
- One or more local Kristals, each in its own directory with a `kristal.workspace.json` file.

## Steps

1. Extract Konstellation, for example to `C:\mycode\Konstellation\Konstellation`.
2. Keep the Kristals in their **existing directories**, for example `C:\mycode\Kristal\locals\A-Kristal-Catho`.
3. Confirm that `config/local-catalog.json` points to the correct **parent directory** of your Kristals.
4. Double-click **`Konstellation.cmd`**. On first launch it may install npm dependencies and run `astro build`.
5. If necessary, open **http://127.0.0.1:4321** in a browser.
6. In **My Kristals**, choose an available entry and click **Open in Explorer**.

Neutral mode must not load Théophile or Catho implicitly. The interface waits for the user's choice.

## Optional Framework v11 path

The separate `/v11` page **does not use the My Kristals selector**. It appears only when `KONSTELLATION_V11_CONFIG` references an explicitly authorized private configuration with pinned external Framework and Integration Pack sources. See [[Framework v11 local reader|Local-V11-Reader]].

**Dependency note:** this snapshot has no `package-lock.json`. `Konstellation.cmd` runs `npm install` when `node_modules` is missing, which is acceptable only as a development setup, not evidence of a reproducible qualified release. `npm ci` requires restoring the matching committed lockfile first.

## Example directory layout

```text
C:\mycode\
├── Konstellation\Konstellation\
│   ├── Konstellation.cmd
│   ├── config\local-catalog.json
│   ├── package.json
│   └── server\ ...
└── Kristal\locals\
    ├── A-Kristal-Catho\kristal.workspace.json
    └── Another-Kristal\kristal.workspace.json
```

## If the list is empty

Check the `directory` field in `config/local-catalog.json`, confirm that the directory exists, and verify that `kristal.workspace.json` is located **directly in each immediate subdirectory**. Unsupported Kristals may be listed as unavailable. The application does not recursively scan every drive.

See [[Windows Installation|Windows-Installation]], [[Selecting a Kristal|Selecting-a-Kristal]], and [[Troubleshooting|Troubleshooting]].
