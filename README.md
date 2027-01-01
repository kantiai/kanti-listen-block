# Kanti Tiny Listen Block for WordPress

A "Listen to this post" button with an English voice that runs in your visitor's browser. No API key, no monthly fee.

**[Hear it](https://kantiai.com/?utm_source=wordpress&utm_medium=listing)**: type a sentence and listen.

![A Listen button and the post being read aloud](preview.png)

## Quick start

1. Download `kanti-listen-block-1.0.4.zip` from the [latest release](https://github.com/kantiai/kanti-listen-block/releases/latest).
2. In WordPress Admin, open **Plugins > Add New > Upload Plugin**, choose the file and activate it.
3. Add the block **Listen to this post (Kanti Tiny)** to a post, a page, or the Single Posts template.

## Why this one

- The speech is made in the visitor's browser. Your server does no work and stores no audio files.
- There is no account, no API key and no word limit.
- The text of your posts is sent to nobody.
- The voice loads only when a visitor presses the button, and long posts start to play right away.
- Visitors can pause, continue and stop. The state is told to screen readers.

![The button on a post while it is reading](screenshot-1.png)

English only.

## What we ran

WordPress 7.2 with PHP 8.3: the block in the editor, and play, pause, continue, stop and the end of a post in Chromium, with no errors. The voice matches the reference on 50 of 50 sentences. The player and both voice files of 1.0.4 were run in Chromium and WebKit on a plain page. Their source is in [kanti-sdk](https://github.com/kantiai/kanti-sdk/tree/main/addons/core/wasm).

A voice made for your site: https://kantiai.com/for-products/

The plugin is GPL-3.0-or-later. The voice engine is Apache-2.0. See `NOTICE` and `CMUDICT-LICENSE`.
