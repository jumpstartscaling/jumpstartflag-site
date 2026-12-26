# jumpstartflag-site source dossier

[Source revision](https://github.com/jumpstartscaling/jumpstartflag-site/commit/c2c3539477c063f93c8c5b3a874284e00db37bdb) · GitHub ID 1194772929

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 329 tracked paths at the checked commit. It contains 2 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Order the article index by publication date](https://github.com/jumpstartscaling/jumpstartflag-site/blob/c2c3539477c063f93c8c5b3a874284e00db37bdb/src/pages/intel/index.astro#L8-L8) — The site sorts the Intel collection by publication time and renders the newest articles first.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Order the article index by publication date](https://github.com/jumpstartscaling/jumpstartflag-site/tree/c2c3539477c063f93c8c5b3a874284e00db37bdb/src/pages/intel) · [line 8](https://github.com/jumpstartscaling/jumpstartflag-site/blob/c2c3539477c063f93c8c5b3a874284e00db37bdb/src/pages/intel/index.astro#L8-L8)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `b71a324b7a57b6938b797474ebd2b0d1d4a15288` and the count with 329 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse c2c3539477c063f93c8c5b3a874284e00db37bdb^{tree}
# Count tracked entries
git ls-tree -r -z --name-only c2c3539477c063f93c8c5b3a874284e00db37bdb | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read order the article index by publication date
git show c2c3539477c063f93c8c5b3a874284e00db37bdb:src/pages/intel/index.astro | nl -ba | sed -n '6,10p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
