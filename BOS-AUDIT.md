# BOS audit — HushTelegram fork (2026-12-17)

Upstream: SysAdminDoc/HushTelegram v0.0.29, GPL-3.0, Telegram 13.4.6
(org.telegram.messenger.web 74219 / org.telegram.messenger 74211), Plus Messenger 13.4.3.0.

## Cut in this fork (patch removed, feature unreachable)
- Free proxies (incl. V2Ray-style servers): downloaded public MTProto proxy lists
  from third-party GitHub/jsDelivr lists and routed Telegram through strangers' proxies.
- Bot token sign-in.
- Test server sign-in.
- Bypass integrity check (Play Integrity / SafetyNet / certificate spoofing).
Extension classes for these remain in the shared extension (deeply referenced by
settings UI) but their SettingsStatus stubs stay false because no patch enables
them, so the features cannot turn on.

## Defaults changed
- Repair Firebase push: patch default off AND in-app setting default off.
  It spoofs Telegram's original certificate to Firebase Installations; enable
  manually only if push does not arrive.
- Release check: already off by default; endpoint moved from upstream repo to
  this BOS fork (api.github.com, one GET/day max when enabled).

## Audit findings (static, source only)
- No analytics/tracker SDKs, no advertising ID / ANDROID_ID collection in extension.
- Disable analytics on by default; ghost mode, keep-deleted, view-once,
  outside/AI translate, lyrics (lrclib.net), UnifiedPush all off by default.
- Network in extension only for opt-in features: Google/AI translate (user key),
  lyrics, release check (off), UnifiedPush endpoint (user-chosen), local
  127.0.0.1 video stream server. Clipboard only on user tap (copy ID/name/paste).
- No Runtime.exec / DexClassLoader / loadLibrary in extension or patches.

## Caveats
- Patched Telegram violates Telegram ToS; account restriction risk exists.
- Sign-in may hit API_ID_PUBLISHED_FLOOD; own API ID from my.telegram.org may be needed.
- Stock Telegram must be removed (different signature); secret chats on the
  phone are lost. Back up the Morphe signing key.
- No Liquid Glass patch exists upstream; none added.
- Not device-tested by Orion.

## 2026-12-18 tracker defaults
- Strip link tracking in-app setting now defaults ON (was off): tracking tags are removed from opened/shared links by default. Disable analytics already default ON. Local URL cleaning only, no network/trackers added. Copy/paste and sent-link cleaning switches unchanged.
