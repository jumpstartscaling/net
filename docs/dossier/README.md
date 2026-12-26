# net source dossier

[Source revision](https://github.com/jumpstartscaling/net/commit/9c959f681961482e3804c7982782706e8e1bf690) · GitHub ID 1114718401

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 736 tracked paths at the checked commit. It contains 16 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Load homepage content concurrently](https://github.com/jumpstartscaling/net/blob/9c959f681961482e3804c7982782706e8e1bf690/frontend/src/pages/index.astro#L18-L18) — The homepage combines site settings, navigation and page content in one asynchronous operation.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
