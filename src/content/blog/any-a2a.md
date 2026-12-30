---
title: "any-a2a: a local coding agent behind an A2A endpoint"
description: "Put a local coding agent behind an A2A 1.0 endpoint with one Rust binary, and reach it over Tailscale or from Termux."
pubDate: 2026-12-30
tags: [a2a, coding-agents, omp, rust, tailscale, termux]
draft: false
---

Muse can now make a call and talk in real time. Tailscale support keeps the machines on my tailnet one hop away. The one I want it to call runs OMP.

Until now, every OMP task went through Hermes. Hermes held the session, forwarded the message, sent the reply back. That worked. But OMP handles the work on its own now, so a relay that only relays is a layer I no longer need. Its session handling was never quick.

What OMP lacks is an A2A endpoint. any-a2a is a single Rust binary that puts one in front of a local CLI agent or an HTTP service. Point it at omp, Claude Code, Codex, an n8n webhook, or another supported adapter, and any A2A client on the network can send tasks to that agent. The server itself spawns the agent, forwards the message, waits for the reply, and returns a normal A2A task. The agent is unchanged.

I checked the agent card, the Host check, and the token error against the v0.2.0 binary on Linux arm64. I have run the stack on Android, but not from Termux: an old OnePlus 6 on Android 17 (DerpFest), Alpine in a KernelSU chroot, with omp, any-a2a, and Tailscale installed and wired together. The Termux commands below are untested as written.

## Install

What you download is a bare binary from the release page. Pick the asset for your platform.

```sh
curl -fL -o any-a2a \
  https://github.com/fesqin/any-a2a/releases/download/v0.2.0/any-a2a-v0.2.0-linux-aarch64
chmod +x any-a2a
sudo install -m 755 any-a2a /usr/local/bin/

any-a2a --version
# any-a2a 0.2.0
```

## Start an omp server

```sh
export A2A_AUTH_TOKEN="$(openssl rand -hex 24)"
any-a2a omp --cwd ~/project --port 9000 --approval-mode yolo
```

`--cwd` sets the directory omp works in, `--port` the listen port, and `--approval-mode` whether omp can edit files without asking. The default name combines the product and the folder name, so the server shows up as `omp (project)`.

The agent card is at `/.well-known/agent-card.json`:

```sh
curl -s http://127.0.0.1:9000/.well-known/agent-card.json \
  | jq '{name, url, protocolVersion, supportedInterfaces}'
```

```json
{
  "name": "omp (project)",
  "url": "http://localhost:9000/",
  "protocolVersion": "1.0",
  "supportedInterfaces": [
    { "protocolBinding": "JSONRPC", "protocolVersion": "1.0", "url": "http://localhost:9000/" },
    { "protocolBinding": "HTTP+JSON", "protocolVersion": "1.0", "url": "http://localhost:9000/" }
  ]
}
```

## Send a task

A2A 1.0 uses PascalCase JSON-RPC methods, so the method is `SendMessage`. The caller's message needs `role: "ROLE_USER"`; text parts don't need a `kind`. Save this to `req.json`:

```json
{"jsonrpc":"2.0","id":"1","method":"SendMessage","params":{"message":{
  "messageId":"m-1","role":"ROLE_USER","parts":[{"text":"Reply with exactly the word: pong"}]}}}
```

```sh
curl -s -X POST http://127.0.0.1:9000/ \
  -H 'Content-Type: application/json' \
  -H 'A2A-Version: 1.0' \
  -H "Authorization: Bearer $A2A_AUTH_TOKEN" \
  --data @req.json
```

The response is a task. The text appears in both `status.message.parts` and `artifacts[].parts`. The ids below are shortened.

```json
{"jsonrpc":"2.0","id":"1","result":{"task":{
  "id":"41a5680f-...","contextId":"7c078f74-...",
  "status":{"state":"TASK_STATE_COMPLETED","timestamp":"...","message":{
    "role":"ROLE_AGENT","messageId":"eb4d0800-...","taskId":"41a5680f-...",
    "contextId":"7c078f74-...","parts":[{"text":"pong"}]}},
  "artifacts":[{"artifactId":"d173ad20...","parts":[{"text":"pong"}]}]}}}
```

A missing or wrong token returns HTTP 401 with `{"jsonrpc":"2.0","id":"1","error":{"code":-32600,"message":"authentication required"}}`. The agent card stays public.

## Configuration file

Flags get long if you start the server often. `any-a2a serve --config any-a2a.toml` reads the same settings from TOML:

```toml
[server]
host = "127.0.0.1"
port = 9000
allowed_hosts = ["agent.mytailnet.ts.net"]

[agent]
name = "omp (project)"
working_dir = "/home/me/project"

[adapter]
type = "omp"
approval_mode = "yolo"
```

CLI flags override file values, and file values override defaults. A misspelled field is rejected rather than ignored.

`[adapter] type` selects what gets wrapped: `claude`, `codex`, `antigravity`, `pi`, `omp`, `openclaw`, `dsh-headless`, `n8n`, `ollama`, or `command`. The HTTP adapters (n8n and Ollama) use the same server and A2A layer as the CLI adapters.

## Reaching it through Tailscale

The default bind is `127.0.0.1:9000`. Tailscale Serve can give that port an HTTPS address inside your tailnet:

```sh
tailscale serve --bg 9000
tailscale serve status
```

Requests then arrive with the tailnet hostname in the Host header. On a loopback bind, any-a2a accepts only `localhost` and `127.0.0.1` unless the name is in `allowed_hosts`, so a request to the Tailscale name gets a 403 until you add it. The list takes hostnames without a scheme or port.

```sh
curl -s -o /dev/null -w '%{http_code}\n' \
  -H 'Host: agent.mytailnet.ts.net' \
  http://127.0.0.1:9000/.well-known/agent-card.json  # 403 without allowed_hosts
```

The `url` in the agent card comes from `host` and `port`, not from the request Host header. With the default bind it stays `http://localhost:9000/`, so point clients at the Tailscale URL yourself. That detail cost me a few minutes on the first try.

`tailscale serve` keeps this inside the tailnet. `tailscale funnel` publishes it to the internet. Then the token is the only check before a stranger can run the agent with your permissions.

To run it across reboots, use a systemd unit:

```ini
# /etc/systemd/system/any-a2a.service
[Unit]
Description=any-a2a omp server
After=network.target tailscaled.service

[Service]
User=fqin
EnvironmentFile=/etc/any-a2a/env   # A2A_AUTH_TOKEN=...
ExecStart=/usr/local/bin/any-a2a serve --config /etc/any-a2a/any-a2a.toml
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

On Windows, NSSM does the same job: it runs the executable as a service and keeps `A2A_AUTH_TOKEN` in the service environment.

## Android with Termux

The release also has an `android-aarch64` build. Install Tailscale on the phone, join the same tailnet, then download the binary in Termux:

```sh
pkg install -y curl termux-api

curl -fL -o any-a2a \
  https://github.com/fesqin/any-a2a/releases/download/v0.2.0/any-a2a-v0.2.0-android-aarch64
chmod +x any-a2a && mv any-a2a "$PREFIX/bin/"

termux-wake-lock
export A2A_AUTH_TOKEN="$(openssl rand -hex 24)"
any-a2a omp --cwd ~/projects/demo --port 9000 --approval-mode yolo
```

The binary goes in `$PREFIX/bin` because that directory is already on PATH. The agent CLI you choose also has to be installed inside Termux; any-a2a can only launch what it can see there. `termux-wake-lock` keeps Android from suspending the process while it serves.

The Tailscale Android app does not provide `tailscale serve` inside Termux, so there is no local HTTPS front. Bind the network interface instead:

```sh
any-a2a omp --cwd ~/projects/demo --host 0.0.0.0 --port 9000 --approval-mode yolo
```

Other devices on the tailnet reach it at `http://100.x.y.z:9000/`. That traffic crosses the WireGuard tunnel. Non-loopback binds skip the Host header check, so this path doesn't use `allowed_hosts`. It still needs the token.

## omp adapter options

Besides `approval_mode` (`always-ask`, `always-ask-cached`, `write`, `yolo`), the omp adapter accepts `model`, `session_dir`, `startup_timeout` (30 seconds by default), `cancel_grace_timeout` (10 seconds), `enforce_single_context`, `image_input`, and `image_mime_types`.

On a headless host I leave `always-ask` off. Nobody is there to confirm the prompt, so the task sits until the timeout. What I use is `write` or `yolo`.

`args` passes extra CLI flags to omp. Leave out `--no-tools` unless you mean it: it keeps only the built-in tools named in `--tools`, so with no list the agent loses bash, read, and glob and reports them as missing. It cannot fix that from inside the session.

Image input adds a requirement. Setting `image_input = true` requires `--no-extensions` in the adapter args. With images enabled, omp also rejects `-e`, `--extension`, `--trusted-extension`, `--hook`, and `--plugin-dir`; validation fails on those combinations.

## Limits

- any-a2a keeps its task records in server memory, not in the agent: a restart drops the task history. Finished tasks are capped at 1,000, and active tasks are never evicted.
- No `A2A_AUTH_TOKEN` means no authentication. On loopback that's fine; anywhere else it's a bad idea.
- An agent with tool access runs as the user who started the server. Keep the socket on loopback or the tailnet, and put the token in an environment file rather than the command line. On a Windows box where the server ran as a service, my agent ran `nssm stop` on its own service during a test and the task died mid-turn.
- omp keeps its working conversation in `session_dir`, and long-term memory lives in its memory backend (Hindsight in my setup), so clearing the session does not wipe that memory. A session with unfinished todo items keeps scheduling itself continuations, so the next `SendMessage` can fail with `omp rejected the prompt: Agent is already processing`. Stop the server, clear `session_dir`, and start it again when you want a fresh working session.

Source: https://github.com/fesqin/any-a2a.
