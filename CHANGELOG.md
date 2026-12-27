# Changelog

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

# CHANGELOG

## 1.4.0

- Background mode (`--background` / `AGENT_BROWSER_BACKGROUND` env var)
  - New tabs open in background without activating via `Target.createTarget` `background: true`
  - Tab switches skip `Page.bringToFront` to preserve user's current view
  - Navigation skips `Page.bringToFront` after navigation
  - Auto-connect respects flag for initial fresh tab

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
