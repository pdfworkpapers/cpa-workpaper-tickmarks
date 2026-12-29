# US CPA Workpaper Tickmarks & 10-Key Calculator Tape Reference

A clean, open-source JSON specification and reference legend of standard US CPA / EA tax & audit workpaper tickmarks (`✓`, `✗`, `F`, `PY`, `TB`, `PBC`, `W-2`, cross-references, and preparer sign-off blocks) plus a standardized 10-key adding machine paper tape schema.

Maintained alongside **[PDFWorkpapers](https://pdfworkpapers.com/)** — a 100% local, zero-upload offline PDF workpaper & 10-key calculator tape workbench for macOS and Windows (no Adobe Acrobat required).

## Standard CPA Tickmark Legend

| Symbol | Code | Standard Meaning | Typical Document |
| :--- | :--- | :--- | :--- |
| `✓` (Red) | `CHECK` | Agreed to source document / verified | W-2, 1099-INT, 1099-DIV, K-1 |
| `✓` (Green) | `FOOT_ITEM` | Included in 10-key calculator tape footing | Bank statement, expense ledger |
| `✗` (Red) | `CROSS` | Exception / open reviewer follow-up | Missing receipt, variance |
| `F` | `FOOTED` | Column vertically footed and verified | Schedule C, Trial Balance |
| `PY` | `PRIOR_YEAR` | Agreed to prior-year filed tax return | Carryforwards, depreciation |
| `TB` | `TRIAL_BALANCE` | Tied to client Trial Balance / GL | 1120S / 1065 workpapers |
| `PBC` | `PBC` | Prepared By Client | Client-supplied Excel / PDF |
| `W-2` | `W2_TIE` | Tied directly to Form W-2 | Form 1040 Line 1a |

See the full interactive reference & free offline workbench:
- [Accounting Tickmarks PDF Guide](https://pdfworkpapers.com/accounting-tickmarks-pdf/)
- [10-Key PDF Calculator Tape Tool](https://pdfworkpapers.com/pdf-calculator-tape/)
- [Offline Fullscreen Workbench (Mac & Windows)](https://pdfworkpapers.com/app/)

## Files

- `tickmarks.json` — Machine-readable standard CPA tickmark definitions (symbol, hex color, keyboard shortcut, audit meaning).
- `tape-format.json` — Standardized 10-key calculator tape JSON schema & footing example.

## License

MIT — free to reuse in internal firm SOPs, scripts, and accounting tools.
