# Agent notes

- This is nocetfy's fork of olddonkey/cache-refresher, published as the marketplace `claude-cache-refresher`. The
  plugin keeps the name `cache-refresher`, so its commands keep their names. The `upstream` remote is the original:
  merge `upstream/main`, and keep the fork's changes small so the merges stay clean.
- The README is in two files: `README.md` in Chinese and `README.en.md` in English. Change both.
- Check with `claude plugin validate .` and test with `claude plugin test .`. The type warnings validate prints for
  `hooks/register.tsx` and for the upstream tests come from upstream, which was written against older engine types;
  tests the fork adds pass `...COMMAND_SITE` to `$.command.run` and answer `model.fork` with `isAnswered: true as const`,
  and add none.
- The plugin's store is per plugin and marketplace: `~/.claude/plugins/store/cache-refresher_<marketplace>-<hash>.json`,
  the hash the first 12 hex digits of the SHA-256 of `cache-refresher@<marketplace>`. Moving from the upstream
  marketplace to this one starts an empty store unless the old file is copied to the new name first. That file also
  records whether the mod turned idle compaction off, which only the same store can turn back on.
- To release, set `version` in `.claude-plugin/plugin.json` to the upstream version with a `-fix.N` suffix, add the
  change to `CHANGELOG.md`, commit, then push an annotated tag `vX.Y.Z-fix.N` with the same message. Installed copies
  only update when that version changes.
