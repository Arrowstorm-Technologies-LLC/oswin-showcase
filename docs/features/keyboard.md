# OSWIN Keyboard

Dictation and translation in every app, served by the private OSWIN server instead of a cloud keyboard service. The
keyboard is a fork of an open-source Android keyboard (and stays under that project's GPL-3.0 license); the OSWIN
parts are the dictation, translation and clipboard integration.

## What it adds

- **A full input method**: layouts, themes, clipboard history and emoji, from the upstream project.
- **Dictation strip.** A mic key sends speech to the server's local speech model and commits the text. When the server
  is unreachable it falls back to the phone's own recognizer.
- **Translation.** Translate typed text before sending, with a language chip.
- **Chat notification translation** (opt-in): for chosen apps and conversations, an English translation appears under
  incoming messages, and the reply is translated back into the other person's language.
- **Emoji, GIF and sticker panel** with GIF search and a pack of 16 original stickers.
- **Clipboard push.** The server can place text on the phone's clipboard through the keyboard (for example, a command
  to paste on another machine).

- **Terminal keys.** In the phone's [terminal](phone.md#a-real-terminal), a row adds Ctrl, Esc, Tab, arrows, interrupt,
  copy and paste.

## Privacy by design

Typed text is never stored or logged. Dictation audio goes only to the owner's server and is not kept. Translation of
notifications is opt-in per app and per conversation.

## Settings

One screen to enable and choose the keyboard, grant the mic permission, set translation languages, and pick the apps
and conversations that get notification translation.

## On film

[![Dictation in any app, then a translation to check](../../media/reels/posters/f-keyboard.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 8 at 6:50: dictation, then a Spanish translation shown for you to check before it replaces your text (the app's own demo host and invented sentences).

All reels and their chapters: [Reels](../reels.md).
