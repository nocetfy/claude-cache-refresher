# Changelog

This fork's versions are the upstream version with a `-fix.N` suffix. For 0.2.4 and earlier, see
[olddonkey/cache-refresher](https://github.com/olddonkey/cache-refresher).

## 0.2.4-fix.1 (2026-12-09)

### Fixed

- A refresh or a message whose reply came back after the last refresh's lifetime had run out no longer counts as proof
  that refreshes do not extend the cache. The API served it at some moment between when it was sent and when its reply
  came back, and the mod judged it by when it was sent. A refresh that went out five minutes before expiry and was held
  up on the way for seven minutes (retries, a slow network) found a cache that had simply expired. That one miss
  outweighed every refresh seen to work before it and held auto-refresh to one per idle period, whatever limit was set.
  Now a touch counts only when the whole stretch from sending to reply lies past the turn's own lifetime and within the
  last refresh's.

### Changed

- The marketplace is `claude-cache-refresher` (nocetfy/claude-cache-refresher). The plugin keeps the name
  `cache-refresher`, so its commands keep their names.
