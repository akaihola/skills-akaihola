---
name: one-shot-vision-calls
description: Send one image plus a text prompt to a cheap vision model and get one answer back, from a script, through the Claude Code or Codex subscription logins or a local llama.cpp model, with the least per-call overhead. Use when batch-describing images, video contact sheets or screenshots, or when comparing models on the same inputs.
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
