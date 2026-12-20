---
name: siri-say
description: Speak text aloud on macOS with Siri voices, save spoken audio or voice memos to a file, or inspect installed macOS voices. Use when the user asks to read something aloud, notify by voice, generate an audio clip, or list/pick a voice.
---

Use `siri-say` to turn text into natural macOS speech (including Siri voices). Run `siri-say --help` for the full option list; follow the conventions below whenever invoking it.

## Write for the ear

- Write plain conversational speech meant to be heard, not read.
- **Live alerts:** keep them to a 5-second coworker voice note (1–2 short sentences, ~5–15 words).
- **Longer summaries (>15 seconds):** save a voice memo with `--out <file>.m4a` instead of speaking out loud.
- Paraphrase code, file paths, URLs, stack traces, and Markdown into natural spoken words (e.g. "the auth tests failed", "pull request 8") — never read raw syntax or secrets aloud.

## Invoke cleanly

- **Auto-detect language by default:** omit `--lang` unless the user asks for a specific language or accent.
- **Non-blocking live playback:** always pass `--queue` and run in the background with output discarded so you don't block and parallel agents don't talk over each other:
  ```sh
  siri-say --queue "The build has finished" >/dev/null 2>&1 &
  ```
- **Multi-sentence or special-character text:** pipe through `stdin` with a single-quoted heredoc so shell quoting never breaks:
  ```sh
  siri-say --out summary.m4a <<'EOF'
  Your spoken summary goes here.
  EOF
  ```
- **Voices:** run `siri-say --list [lang]` to inspect installed Siri and enhanced voices; pass `--voice <identifier>` only when the user asks for a specific voice.
- **Sandboxed shells:** `siri-say` runs interpreted via `swift` and uses macOS speech/audio services, which shell sandboxes typically block (and `>/dev/null 2>&1 &` will silently hide the failure). Run it outside the sandbox when your environment sandboxes commands.
- **Not installed:** if `siri-say` is missing, tell the user to install it (`brew install marcomontalbano/tap/siri-say`) rather than silently falling back to `say`.
