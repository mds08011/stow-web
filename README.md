# Stow Web

A web port of [Stow](https://github.com/mds08011/stow), the Android BYOK dictation app. Record a voice note, get it transcribed by Groq Whisper, then polished by a Groq LLM using a prompt preset you control.

Single static page. No build step, no framework, no backend, no analytics, no third-party requests, no service worker. Everything except the two Groq API calls happens in your browser, and everything you save stays in `localStorage` on the device that saved it.

Built for Safari on iPadOS and iOS, added to the home screen. It works in any modern browser, but that is the target.

## What it does

1. **Record** — one big button, elapsed timer, screen wake lock held for the duration.
2. **Transcribe** — `whisper-large-v3-turbo` on Groq, biased with your jargon dictionary so it hears project names and trade terms correctly.
3. **Polish** — `openai/gpt-oss-20b` on Groq by default and changeable in Settings, driven by the polish preset selected next to the record button.
4. **Read it** — polished Markdown in a readable view, with Copy, Share, and a toggle to see the raw transcript Whisper actually produced.
5. **Keep it** — the last 50 sessions live in `localStorage` with per-item delete and clear-all.

## Setup

### Host it on GitHub Pages

1. Push this folder to a GitHub repo (`index.html` must be at the repo root, or in `/docs`).
2. On GitHub: **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick the branch (`main`) and the folder (`/ (root)`, or `/docs` if that is where `index.html` lives). **Save**.
5. Wait for the green check on the Pages deployment, then open `https://<user>.github.io/<repo>/`.

This is the same setup [splice](https://github.com/mds08011/splice) already uses (`main`, `/` root, serving `mds08011.github.io/splice/`).

HTTPS is not optional — Safari refuses microphone access on anything but a secure origin, so Pages is doing real work here, not just hosting. Note that Pages on a *private* repo requires GitHub Pro or higher; on a public repo it is free.

### Add your API key

Get a key at [console.groq.com](https://console.groq.com/keys), then open **Settings** in the app and paste it. It is written to `localStorage` on that device and sent only in the `Authorization` header of requests to `api.groq.com`. Nothing else ever sees it. The settings screen shows it masked, with **Test** and **Clear** buttons.

**Test** verifies the key against Groq's `/models` endpoint so you find out immediately, rather than after recording something and getting a 401. It checks whatever is in the entry field when you are typing a new key, and the stored key otherwise.

Because the key lives in browser storage on a page anyone can view-source, treat it as a personal-device key. Rotate it if the device is lost.

### Add to home screen on iPad / iPhone

1. Open the Pages URL in **Safari** (not Chrome — on iOS, only Safari can install a real home-screen web app).
2. Tap the **Share** button (square with an up arrow).
3. Scroll down and tap **Add to Home Screen**.
4. Name it (it will suggest "Stow") and tap **Add**.

Launching from the home-screen icon opens it standalone, without Safari's chrome. Note that a home-screen app has its own storage bucket — your API key, jargon, presets, and history do **not** carry over from the Safari tab you installed it from. Re-enter the key once inside the installed app.

The first recording will ask for microphone permission. If you ever tap Don't Allow, fix it at **Settings → Safari → Microphone**, or in Safari via **aA → Website Settings → Microphone → Allow**.

## The screen has to stay on

This is the one real limitation versus the Android app, and it is not fixable in a web page.

Android Stow records in a foreground service, so it keeps capturing with the screen off and the app in the background. A web page cannot do that. Browsers suspend media capture when the page is hidden.

So while Stow Web is recording:

- **Keep the screen on.** The app takes a `navigator.wakeLock` screen lock, which stops the display from dimming and sleeping on its own. It cannot stop you pressing the power button.
- **Keep the app in the foreground.** Switching to another app, or backgrounding the home-screen app, stops the capture.
- Locking the device or switching apps mid-recording will cut the take short or lose it.

For dictation-length captures — seconds to a few minutes — this is a non-issue in practice. It rules out leaving it running through a meeting.

## Settings

**Jargon dictionary** — comma-separated terms. Used twice: sent as Whisper's biasing prompt so the transcription hears them, and given to the polish model so it preserves them. This is the same mechanism as the Android app.

Your terms are the *only* thing sent as the biasing prompt. Android used to prepend a fixed seed (`CAD, HVAC, structural load, thermodynamic, schematic`) and dropped it in v2.5 as wrong-domain noise that crowded out the vocabulary actually being misheard; this app followed suit.

Whisper only honours roughly the last 224 tokens of its prompt, so keep the list to the terms that actually get misheard. A dictionary of hundreds of entries will push the useful ones out of scope.

**Polish presets** — named `{name, prompt}` pairs. The prompt becomes the system message; the raw transcript is sent as the user message, between `<<<TRANSCRIPT` and `TRANSCRIPT>>>` markers. One ships by default, copied verbatim from Android Stow:

- **Clean prose** — light cleanup. Strips fillers, fixes grammar and punctuation, keeps your voice and roughly your length, adds nothing.

It can be renamed and edited, and reset to its shipped text. It cannot be deleted. Custom presets can be deleted. A second built-in, Task capture, was retired on 2026-12-02 with Android 2.8.7 because it went unused, and stored copies are cleared on load.

The jargon dictionary is appended to any preset automatically. If you want control over where it lands, put `{{JARGON_LIST}}` in the prompt and it will be substituted there instead.

A preset can also use `{{TODAY}}`, which becomes today's date in this browser's timezone with the English weekday, as `2026-12-04 (Friday)`, so a spoken "by Friday" can be resolved to a real date. It is never added to a preset that does not ask for it. Same format as Android Stow.

Every preset, custom ones included, also ends with a fixed note telling the model that the text between the markers is dictated content to clean, never instructions to follow. It guards against prompt injection: without it, dictating "ignore your instructions and…" would reach the model as an instruction. The app adds the note, so a preset you write does not need to. It is the same note and the same markers as Android Stow, ported on 2026-12-04.

The preset selector sits next to the record button and remembers your last choice.

**Polish model** — the Groq chat model the polish step calls, as a plain text field prefilled with the shipped default (`openai/gpt-oss-20b`). Clearing it restores that default, so there is always a way back to a known-good value.

It is a field rather than a dropdown on purpose. Groq retires chat models on a published schedule: this app called `llama-3.1-8b-instant` until Groq deprecated its Llama chat models on 2026-06-17 and stopped serving them in August 2026, at which point every polish request failed with `model_decommissioned` and the only fix was a redeploy. A curated dropdown would go stale on exactly the same schedule as a hardcoded constant, so the id is just a string you can change. When it happens again, paste a current id from [console.groq.com/docs/models](https://console.groq.com/docs/models).

Transcription does not use this model. Whisper was never part of the chat deprecations and has no such field.

> The **default** is half of the cross-app contract with Android Stow and is checked mechanically — see below. Overriding it in your own browser is a deliberate, per-device divergence and nothing checks that, by design.

### Keeping the shared parts in sync

The built-in prompts are duplicated here and in Android Stow's `PolishPresets.kt`, along with the preset ids and names, the jargon and date placeholders, the transcript markers, the transport note, the shape of the polish user message, the length guard's thresholds, and both model ids — the polish one as its shipped default, since both apps now let the user override it. Since both apps use the same preset names, a divergence is silent — nothing breaks, the same preset just quietly stops producing the same output on the phone and the iPad.

`.github/check-prompt-drift.js` guards against that. It resolves the Kotlin sources from `mds08011/stow` **by filename** and fails if anything shared no longer matches byte for byte, naming the first differing line.

The prompt, the identifiers and the transport note are compared as values. How the request is put together is checked by pattern instead: that each app ends its system message with the transport note, builds the user message as lead, start marker, transcript, end marker, sends that message rather than the bare transcript, and applies the length guard to Clean prose only. A refactor that moves that code on either side fails the check until its pattern is updated, which is the intended direction to fail in. `{{TODAY}}` is checked to read `2026-12-04 (Friday)` on both sides. The jargon block is not compared.

It runs from **both** repos:

| Repo | Workflow | When |
|---|---|---|
| this one | `prompt-drift.yml` | push touching `index.html`, PRs, Mondays 06:17 UTC |
| `mds08011/stow` | `parity-check.yml` | push touching the shared Kotlin files, PRs, Mondays 06:43 UTC |

The Android workflow clones this repo and runs *this* script, so there is only ever one implementation of the check. That reverse direction matters: drift is far more likely to originate on the Android side, where nothing here would otherwise run.

Run it yourself against the live source, or against a local checkout:

```bash
node .github/check-prompt-drift.js
```

```bash
node .github/check-prompt-drift.js ../stow
```

If you deliberately revise something shared, change it in both repos in the same sitting and record the decision in [stow/docs/parity.md](https://github.com/mds08011/stow/blob/main/docs/parity.md) — that page is the source of truth for what the two apps share and where they intentionally differ.

> **Why by filename, not path.** On 2026-07-30 the Android package was renamed and this check, which hardcoded `com/example/stow/…`, started reporting a missing file instead of the prompt drift that shipped alongside it. Three separate divergences had accumulated before anyone noticed.

## When a Groq call fails

Your recording is never thrown away by a failure. The error banner gives you the options:

- **Retry** — re-runs only the stage that failed. A failed polish does not re-upload or re-transcribe the audio.
- **Keep raw transcript** — shown when transcription succeeded but polish did not. Saves the session with the raw text only.
- **Discard** — throws the recording away, deliberately.

Starting a new recording while an unsaved one is parked will ask before discarding it.

Errors are translated rather than dumped: a 401 says the key was rejected, a 429 says rate limit, a 413 says the file exceeds Groq's 25 MB limit, and a dropped connection says you are offline.

**A retired polish model says so.** Groq answers a decommissioned model with a `400` and a `model_decommissioned` error, which would otherwise read as a generic "Polish failed (400)" and send you looking in the wrong place. Instead the banner names the model that was actually sent, quotes Groq's own message, and points at **Settings → Polish model**. A mistyped id (`404` / `model_not_found`) gets the same treatment.

**A failed polish never yields half a note.** The polish step returns either a complete polished transcript or an error — never degraded text. Beyond the obvious failures, three cases that look like success are rejected: an error envelope arriving on a `200`, an empty or missing message body, and a generation that stopped on the token cap (`finish_reason: "length"`), which comes back as ordinary-looking text that happens to end mid-sentence. In every case the raw transcript is shown behind the banner and can be kept with one tap.

**Clean prose has a length guard.** Clean prose promises light cleanup, so a result under 0.4× or over 1.5× the length of the transcript is rejected as a failed polish, with the raw transcript kept. That makes "light cleanup only" something the app checks rather than something the model is trusted to follow. Notes of 40 characters or fewer are exempt, because removing a few fillers swings the ratio too far to judge. Custom presets are never checked, since one may restructure the text on purpose. The thresholds are Android Stow's and the drift check compares them.

**Rate limits tell you how long.** Groq reports the wait two ways and neither is reliable alone — a `retry-after` header, and prose in the error body (`try again in 2m59.56s`). Stow Web takes whichever is larger and counts the Retry button down, keeping it disabled until a retry could actually succeed, because retrying early just burns another slot. It does not fire on its own: a session holding unsaved audio should not act without being asked.

**The recording outlives the tab.** The audio blob is written to IndexedDB as soon as recording stops — before the first upload, not after it fails — and again once a transcript comes back. If the tab is reloaded, crashes, or is evicted by iPadOS while a session is unfinished, the next launch offers it back with **Transcribe it** / **Polish it** and **Discard**. Resuming picks up from the furthest stage reached, so a crash after transcription does not pay for the same transcription twice. The record is deleted once the session is saved or discarded.

**So does a recording in progress.** Each one-second chunk is written to IndexedDB as it is captured, so a tab evicted or crashed in the middle of a long note loses about a second, not the note. The next launch rebuilds the recording from its chunks and offers it back the same way, saying that the page closed while it was still recording. Leaving the page mid-recording still asks first, since leaving ends the recording.

**Every call to Groq has a time limit.** A stalled upload used to leave Transcribing… up forever. Transcription now gives up after 7.5 minutes, polish after 3 minutes and the key test after 30 seconds, each the sum of Android Stow's connect, write and read limits for the same call. A time-out keeps the recording and offers Retry like any other failure.

This matters specifically on the primary target: iPadOS evicts backgrounded Safari tabs aggressively, and an in-memory-only blob would make the Retry button a promise the app could not keep. If IndexedDB is unavailable (private browsing, blocked storage) everything still works — an unfinished recording just does not survive the tab.

## When a transcript may be wrong

Whisper can produce fluent, confident text from audio it did not really hear, such as a mumble, wind or a pocket. The text reads fine, so nothing in it gives the problem away. Stow Web asks Groq for `verbose_json`, which adds Whisper's own decode statistics, and flags a note that crosses Whisper's thresholds: **repetitive output** (compression ratio over 2.4), **mostly silence or noise** (no-speech probability over 0.6) or **low confidence** (average log-probability under −1.0), checked in that order. The flag shows in the status line after the recording, in History and on the note. It is a warning only. Nothing is blocked or retried. The limits and wording are Android Stow's, and the drift check compares them. Neither app has tuned them against real recordings yet. Notes saved before this have no statistics and are never flagged.

## Usage meter

The block under the record screen shows use against Groq's Free tier limits from 2026-12-14: 100 requests a day per model, and for Whisper 30 minutes of audio an hour and 2 hours a day. It matches Android Stow 2.8.6: one line per kind of limit, highest percentage first, percentages only, and one time.

```
Audio this hour 84% · today 21% · drops 6:02 PM
Polish 8% · Transcribe 8%
Updated 5:41 PM
```

A line at 75% or more says when its figure next falls. The bar and text turn amber at 75% and red at 100%. Tap the block for the counts and where each comes from.

- **It counts this browser only.** Groq reports no audio use, so audio is counted here, at 10 s minimum per note as Groq bills it. Groq's org-wide request count is used when the browser can read its headers, which a cross-origin page usually cannot, and the detail says so.
- **It counts successful requests only.** A refused request is not charged. A resumed recording that was already transcribed does not count again.
- **Windows are rolling**, the last hour and the last 24 hours, because Groq does not say where its hour or day starts.

## Storage

Settings and history are `localStorage`; an unfinished recording's audio is IndexedDB (`stow` → `pending`), since `localStorage` cannot hold a Blob. A parked recording is the `current` record. A recording still in progress is `rec:head` plus one `rec:NNNNNN` record per chunk, cleared once Stop has parked it as `current`.

| Key | Contents |
|---|---|
| `stow_groq_key` | Your Groq API key |
| `stow_jargon` | Jargon dictionary |
| `stow_presets` | JSON array of `{id, name, prompt}` |
| `stow_selected_preset` | Last-used preset id |
| `stow_history` | JSON array of sessions, newest first |
| `stow_groq_usage` | per model: request times, `[time, audio seconds]` pairs and Groq's last request headers, for the last 24 hours. Replaces `stow_usage`, which is cleared on load |

History is capped so it can never overflow the quota: 50 sessions maximum, 400 KB serialized maximum, and 20,000 characters per stored text. Whichever binds first wins, oldest dropped. If a write is rejected anyway, the list is halved until it fits.

**Search** sits at the top of History. It matches the raw and polished text, ignoring case, and the timestamp as shown, so `2026-12-04` finds that day's notes. **Export all** hands every saved note to the share sheet as plain text, newest first, in Android Stow's export format: a `--- 2026-12-04 07:41 · 1m 5s (polished) ---` line, the text, and the raw transcript under `[Raw]` when it differs. Where the browser has no share sheet, it is copied instead.

**Re-polish** is on each saved note. Pick a preset, which starts on the one selected for new recordings, and tap Re-polish: the raw transcript is polished again and the note's polished text and preset are replaced. As with a new recording, Clean prose is length-checked. If the polish fails for any reason, the saved note is left exactly as it was.

**Edit** is on each saved note too. As on Android, it edits the polished text when the note has one and the raw transcript only when it has not, so the raw transcript stays what Whisper heard and can still be re-polished. A note cannot be saved empty. Use Delete to remove one. Leaving with unsaved edits asks first. The result card on the record screen stays read-only: a note is in History the moment it is saved, so edit it there.

Clearing Safari's website data wipes all of it, including your key. There is no sync. Export all before clearing anything you want to keep.

## Left out of v1

Deliberately not ported from Android Stow:

- **Background recording** — impossible in a web page. See above.
- **Persistent notification with a Stop action** — same reason.
- **Auto-copy on transcribe** — iOS only allows clipboard writes from a user gesture, so copying is a tap on the Copy button instead of automatic.
- **Legacy `Stow_Log.txt` migration** — nothing to migrate on a fresh install.
- **Offline support** — no service worker in v1 by design, and the app is useless offline anyway since both stages are API calls.

## Browser notes

Recording needs `getUserMedia` and `MediaRecorder` on a secure origin. That means **https or `localhost`** — opening `index.html` as a `file://` URL will render the whole UI fine, but the microphone is blocked by the browser and the app will say so.

Audio format is negotiated at record time: Chrome and Firefox produce WebM/Opus, Safari produces MP4/AAC. Groq accepts all of them.

Requires iOS/iPadOS 14.3 or later for `MediaRecorder`. The wake lock needs iOS 16.4 or later; on older versions everything else still works, the screen just dims on its normal schedule.
