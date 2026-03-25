# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

JvcPlayer is a Tampermonkey userscript that embeds video/audio players inline on [jeuxvideo.com](https://www.jeuxvideo.com) forum pages. It runs only on:
- `https://www.jeuxvideo.com/forums/*`
- `https://www.jeuxvideo.com/messages-prives/*`

No build system, no dependencies, no package manager — just a single JS file installed via Tampermonkey.

## Installation & Development

- **Install**: Load `jvcplayer.user.js` into Tampermonkey (drag-and-drop or via the raw GitHub URL)
- **Edit**: Use Tampermonkey's built-in editor (Ctrl+S to save and apply changes immediately)
- **Test**: Navigate to a jeuxvideo.com forum thread containing supported video links

## Architecture

Everything lives in a single IIFE in `jvcplayer.user.js`.

### CONFIG (top of file)
Boolean flags to enable/disable each provider. Users set these to `false` to opt out of a provider.

### Provider Handlers
Each provider is an object with:
- `selector`: CSS selector targeting `<a>` links for that provider
- `process(link)`: Replaces the `<a>` with an embedded player

Providers: YouTube, Streamable, WebmShare, Twitter/X, TikTok, Vocaroo, IssouTV, Twitch Clips.

> **Twitch Clips** : l'URL embed requiert obligatoirement `?parent=www.jeuxvideo.com` — sans ce paramètre Twitch bloque l'embed. Gérer les deux formats : `clips.twitch.tv/{clipId}` et `twitch.tv/{channel}/clip/{clipId}`.

### Key helpers
- `makeIframe(src, w, h)` — creates a standard `loading="lazy"` iframe
- `swap(oldEl, newEl)` — DOM replacement
- `inSignature(el)` — returns true if the link is inside a message signature (skip these)
- `match1(str, regex)` — returns first capture group or null

### Main engine
- `processLinks()` — finds unprocessed links (tracked by `data-jvcp-done` attribute), calls each provider's `process()`
- `start()` — iterates CONFIG and calls `processLinks()` for enabled providers
- A `MutationObserver` re-calls `start()` on DOM changes (for live topics / pagination), debounced at 2 seconds

### Embed sizing conventions
- Landscape video: 560×315 px
- Portrait video (e.g. TikTok, Streamable portrait): 330×590 px
- Streamable uses the oEmbed API to detect orientation before choosing dimensions

### Native `<video>` vs iframe
WebmShare and IssouTV use a `<video>` element (those sites block iframe embedding). IssouTV also fetches a JSON endpoint to determine portrait vs landscape before creating the element.
