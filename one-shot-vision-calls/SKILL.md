---
name: one-shot-vision-calls
description: Send one image or audio clip plus a text prompt to a cheap multimodal model and get one answer back, from a script, through the Claude Code or Codex subscription logins, the Gemini API or a local llama.cpp model, with the least per-call overhead. Use when batch-describing images, video contact sheets or screenshots, transcribing audio, or comparing models on the same inputs.
---

# One-shot vision calls

Verified on 2026-11-22 on agent@tinni (Claude Code, Codex CLI 0.170.0,
llama.cpp b11960 from nixpkgs) while describing ten video contact sheets.
Each call below sends one JPEG and one prompt and prints one answer.

## Claude Code subscription (Claude Haiku 5.5)

Pass the image inline as stream-json and turn off everything Claude Code
would otherwise add to the request:

```bash
claude -p --model claude-haiku-5-5 --effort low --tools "" \
  --system-prompt "You describe images." \
  --setting-sources "" --strict-mcp-config --disable-slash-commands \
  --input-format stream-json --output-format stream-json --verbose \
  --no-session-persistence <message.jsonl
```

`message.jsonl` is one line:
`{"type":"user","message":{"role":"user","content":[{"type":"image","source":{"type":"base64","media_type":"image/jpeg","data":"..."}},{"type":"text","text":"..."}]}}`.
The last output line with `"type":"result"` holds `result`, `usage` and
`total_cost_usd`.

- With the three `--setting-sources`/`--strict-mcp-config`/
  `--disable-slash-commands` options a call sent about 3,400 input tokens
  (image and prompt); without them, 29,700.
- `--bare` would cut more, but it ignores the subscription login and needs
  `ANTHROPIC_API_KEY`.
- With the default settings, one call used 640 thinking tokens despite
  `--effort low`; with the options above, none of ten calls used any.

Batch run on 2026-11-24 from akaihola@atom (1,021 video contact sheets,
four calls at a time, inside a `systemd-run --user` service, which used the
subscription login without extra setup):

- 19 minutes in all, about 4 seconds per call.
- `usage` reports the prompt as 1-hour cache writes (about 3,300 tokens a
  call), not as input tokens. `total_cost_usd` summed to $0.86 for the
  batch, which the subscription covers.
- 37 of 1,021 answers (3.6 %) wrote the requested plain headings
  (`Kuvaus:`) in Markdown bold. Normalise them before display instead of
  trusting the format.

## Codex subscription (GPT-6-Luna)

```bash
codex exec -m gpt-6-luna -c model_reasoning_effort=low \
  --ignore-user-config -c project_doc_max_bytes=0 \
  -i image.jpg --skip-git-repo-check --sandbox read-only --ephemeral \
  --json -o answer.txt "PROMPT" </dev/null
```

Run it in an empty temporary directory. Token counts are on the
`turn.completed` line of the JSON output. Codex always sends about 19,000–
20,000 tokens of its own context, even for a one-word text prompt with
`-c model_instructions_file=...` replacing its base instructions; the
options above saved only about 2,600.

## Gemini API: transcribing audio

Verified on 2026-11-23 from akaihola@atom, where `GEMINI_API_KEY` is set
(agent@tinni has no key). POST to
`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent`
with the header `x-goog-api-key`, a part
`{"inline_data": {"mime_type": "audio/flac", "data": BASE64}}` and a text
part with the instructions, plus
`"generationConfig": {"thinkingConfig": {"thinkingLevel": "low"}}`.
Make the FLAC with `ffmpeg -i VIDEO -vn -ar 16000 -ac 1 -c:a flac OUT`;
a 4.5-minute clip is about 4 MB, well inside the inline request limit.

- Audio counts as 25 tokens per second. Prices are on
  `https://cloud.google.com/vertex-ai/generative-ai/pricing`; the AI Studio
  pricing page needs JavaScript and the research runner can't read it.
- `usageMetadata.serviceTier` was `standard` and a Pro preview model
  answered, which indicates a billing-enabled (paid) project.
- Gemini may refuse an input with no `candidates` and
  `promptFeedback.blockReason: "OTHER"`, without explanation. It may also
  return a candidate with no text and `finishReason: "RECITATION"`
  (probably music). Handle both instead of indexing `candidates[0]`.

Full run on 2026-11-23 (916 family-video audio tracks, 12.5 hours):

- 12 refusals (`OTHER`) and 2 `RECITATION` answers, about 1.5 %; 226 tracks
  had no speech.
- The inline request limit is 20 MB, and base64 adds a third. FLAC over
  14 MB (about 15 minutes at 16 kHz mono) was sent as
  `ffmpeg -i VIDEO -vn -ac 1 -c:a libopus -b:a 24k OUT.ogg` with
  `mime_type` `audio/ogg`; clips of 25–65 minutes were transcribed.
- Usage: 1.21 M input and 93 k output tokens (including thinking at
  `low`), $2.52 at $1.50/$7.50 per MTok. Median call 3.3 s, longest 406 s.
- Run long batches as a detached user service, not as a harness background
  task, which dies when the harness restarts:
  `systemd-run --user --unit=NAME -E GEMINI_API_KEY --setenv=PATH="$PATH" --working-directory=DIR bash -c '...'`.
  Make the script skip finished outputs so it can simply be started again.

### Garbled answers and the speech model

Verified on 2026-12-05 from akaihola@atom on the same archive:

- Besides refusing, Gemini 3.8 Flash sometimes invents text for clips
  without speech: one word repeated, or 232 characters for a 3-second
  clip. Three checks catch this without reading the text: the UTF-8 text
  compresses more than 4×, one word makes up more than half of at least
  20 words, or there are more than 25 characters per second of audio. On
  676 transcripts these flagged 7, and a second model and whisper both
  found no speech in 6 of them.
- Treat any `finishReason` other than `STOP` as incomplete, even when
  text came back.
- `models/gemini-3.5-transcribe` is Google's speech model. It answered all
  21 clips that Flash refused, stopped on or garbled (7 with text, 14 no
  speech; a rerun gave the same split). It returns the transcript as one
  line and ignores the prompt's speaker-line request.
- It rejects `thinkingConfig` with HTTP 400 "Thinking level is not
  supported for this model"; leave `generationConfig` out.
- Its paid Tier 1 limit is 10,000 input tokens per minute, so at 25 tokens
  per second one request can hold only about 400 seconds of audio. Over the
  limit it answers HTTP 429 with a `RetryInfo.retryDelay`; waiting 60 s
  and retrying works.
- `GET /v1beta/models` with the same key lists the available models.

## Local whisper.cpp language detection

On 916 family-video audio tracks (2026-11-24, whisper.cpp 1.9.5
large-v3), automatic language detection picked an unlikely language for
103 clips even at p ≥ 0.5: Nynorsk, Javanese, Hawaiian, Chinese and
others, mostly on clips without clear speech. If the possible languages
are known, accept only those and fall back to the main one.

## Local Gemma on llama.cpp

- **Gemma 3:** `llama-mtmd-cli -m MODEL --mmproj PROJECTOR --image IMG -p PROMPT -n 400 --temp 0.2 --no-warmup`
  prints only the answer on stdout. Without `--image` it waits for chat
  input on stdin.
- **Gemma 4:** `llama-mtmd-cli` fails with "this custom template is not
  supported, try using --jinja". With `--jinja` the model thinks first
  (`<|channel>thought`), and `llama-mtmd-cli` has no option to turn that
  off; the thinking used up all 400 answer tokens. Use the server instead:
  `llama-server -m MODEL --mmproj PROJECTOR --host 127.0.0.1 --port PORT --jinja --reasoning off`,
  wait until `GET /health` returns 200 (503 while loading), then POST to
  `/v1/chat/completions` with an `image_url` part whose URL is
  `data:image/jpeg;base64,...`. The model loads once for all images.
- For one-shot text prompts use `llama-completion --conversation
  --single-turn` and strip a trailing `[end of text]`; `llama-cli` is an
  interactive program.
- Store paths from `nix build --no-link` have no garbage-collector root and
  can disappear mid-run. Pin them with
  `nix-store --realise PATH --add-root DIR/gcroots/NAME --indirect`.

A complete script that runs all of these on the same inputs is in Antti's
vault: `docs/tasks/438-trial-a-local-only-searchable-index-of-ten-family-videos-on-tinni.variants.py`.
