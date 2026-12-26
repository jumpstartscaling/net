# net source dossier

[Source revision](https://github.com/jumpstartscaling/net/commit/9c959f681961482e3804c7982782706e8e1bf690) · GitHub ID 1114718401

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 736 tracked paths at the checked commit. It contains 16 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Load homepage content concurrently](https://github.com/jumpstartscaling/net/blob/9c959f681961482e3804c7982782706e8e1bf690/frontend/src/pages/index.astro#L18-L18) — The homepage combines site settings, navigation and page content in one asynchronous operation.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Load homepage content concurrently](https://github.com/jumpstartscaling/net/tree/9c959f681961482e3804c7982782706e8e1bf690/frontend/src/pages) · [line 18](https://github.com/jumpstartscaling/net/blob/9c959f681961482e3804c7982782706e8e1bf690/frontend/src/pages/index.astro#L18-L18)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `efa328f7ba8aa515a70adebafe435f53f6aee8a2` and the count with 736 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 9c959f681961482e3804c7982782706e8e1bf690^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 9c959f681961482e3804c7982782706e8e1bf690 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read load homepage content concurrently
git show 9c959f681961482e3804c7982782706e8e1bf690:frontend/src/pages/index.astro | nl -ba | sed -n '16,20p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
