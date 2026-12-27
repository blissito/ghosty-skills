# Ghosty Studio — agent configuration API

Base: `https://www.ghosty.studio/api/v2/agents/{id}` · Auth: `Authorization: Bearer gat_…`
(agent token) or an owner OAuth2 bearer with `agents:write`. JSON unless noted.
Full spec: https://www.ghosty.studio/openapi.yaml · Docs: https://www.ghosty.studio/docs/configurar

## GET /
Returns `{ id, name, engine, hasMachine, needsRestart, model, models: [{id,label}], prompt, channels, webSearch, mcp, messengerPages: [{pageId,pageName}], starters, tools: { gs: {name: bool}, extensions: {name: bool} } }`.
Every agent has its own machine and disk: files, skills and MCP work on all engines. `needsRestart` (bool) is true for ACP engines (Ghosty · Lite, Goose), where new skills enter after `POST /restart`; on pool engines they enter on the next turn. `hasMachine` is legacy and always `true`.
Add `?full=1` to also get `files: [{path,size}]`, `skills: [{slug,description,files}]` and `extensions: [{name,enabled}]`
(wakes the machine if asleep). Add `?fields=prompt,model` to get only those keys (`id` always).

```bash
curl -s "$B" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN"
```

## PATCH /
Body: any of `{ "name", "model", "prompt", "webSearch": bool, "channels": { "teams": bool, "web": bool, "whatsapp": bool, "messenger": bool }, "starters": ["…up to 5, ≤80 chars"], "tools": { "gs": { "<name>": bool }, "extensions": { "<name>": bool } } }`.
Also `"channelRoles": { "teams": "equipo"|"cliente", "programado": … }` (who talks on that channel; the rest are fixed) and `"email": { "anyFromClients": bool }` (owner only: `email_send` to any address from customer channels). Also `"fallback": bool` (default true: if the owner's Claude key or subscription fails before answering, the turn is retried once with Haiku on Ghosty's key and billed to the plan). CLI: `agents set --web-search --fallback --chat-starters --channel-roles --extensions --email-any`.
`tools.gs` today: `followup_schedule` (schedule a future turn), `file_send` (send a file the agent produced — an https URL — to the person it is talking to: photo/audio/document on WhatsApp and Messenger, a link elsewhere) and `identity_update` (the agent rewrites or appends to its own prompt — it only works when the owner talks to it from Studio or the Mac app; from Messenger/WhatsApp/Teams the call is refused).
`tools.canales` decides per channel: `{ "canales": { "messenger": { "identity_update": false } } }` (channels: `chat` = Studio/Mac app, `teams`, `whatsapp`, `messenger`, `programado`, `prueba`; the GET returns the effective matrix). By default `identity_update` is only on in `chat`.
`tools` turns tools off (`false`) or back on (`true`) by name and merges with what is saved. `tools.gs` are the tools gs lends the agent (the GET lists them all with their state); `tools.extensions` are the machine's `config.yaml` extensions (`developer` = shell + files, `todo`, `analyze`, `easybits`…; `?full=1` returns the real list as `extensions`) and changing them restarts the machine. The veto is enforced: an off tool disappears from the list and is refused when called.
Response: the same as GET plus `aplicado: ["set-prompt", …]` and, after a `prompt` change, `nota`
telling whether a `restart` applies (machine) or the identity simply enters on the next
conversation (no machine). `model` restarts the agent.

```bash
curl -s -X PATCH "$B" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Eres Nora, asistente de la clínica Dental Sur. Contestas en español, corto, y nunca das diagnósticos."}'
```

## PUT /files/{path}  ·  DELETE /files/{path}  ·  GET /files[/dir]
Raw bytes in the body (no multipart, no base64). Max 10 MB. `path` is relative, no `..`.

```bash
curl -s -X PUT "$B/files/precios-2026.pdf" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN" \
  -H "Content-Type: application/pdf" --data-binary @precios-2026.pdf
```
→ `{ path, bytes, en: "/data/work/precios-2026.pdf" }`

## PUT /skills/{slug}  ·  DELETE /skills/{slug}  ·  GET /skills
Body: `{ "markdown": "<SKILL.md content>", "assets": [{ "name": "scripts/x.py", "contentBase64": "…" }] }`.
Max 25 MB total. Then `POST /restart` so the agent loads it.
`GET /skills` also returns `community: [{slug, description, repo, url, license, installed}]` — a curated
catalog of open-source skills (grill-me, caveman, ponytail, karpathy-guidelines, frontend-design,
test-driven-development…). Install one with `PUT /skills/{slug}` and body `{ "fromCatalog": true }` (no markdown needed).

```bash
jq -n --rawfile md SKILL.md '{markdown:$md}' | \
curl -s -X PUT "$B/skills/cotizaciones" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN" \
  -H "Content-Type: application/json" -d @-
```

## GET /mcp  ·  PUT /mcp
Body: `{ "servers": [ …full list… ] }`. Each server is one of:
- `{ "name": "notion", "type": "http", "url": "https://mcp.notion.com/mcp", "headers": { "Authorization": "Bearer …" } }`
- `{ "name": "fs", "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data/work"], "env": {} }`

Names: `a-z 0-9 - _`, max 20 servers. The agent restarts automatically.

## POST /mcp/connect
Adds ONE remote server by its URL without rewriting the list (same name = replaced). Body `{ "name": "notion", "url": "https://…", "token"?: "…" }`.
With `token` it is saved with `Authorization: Bearer <token>` → `{ ok, added }`. Without it gs probes the URL: open server → `{ ok, added }`; OAuth server → `{ authorizeUrl }` (the person opens it; on callback gs adds the server and refreshes its token through its proxy). CLI: `ghosty mcp connect <id> --name … --url … [--from-env VAR]`.

## GET /whatsapp  ·  PUT /whatsapp
Which WhatsApp numbers this agent answers. Numbers belong to the workspace and are paired from Sales
(`salesUrl`); here you only choose who answers. `PUT {"numbers": ["<id>", …]}` leaves the agent
answering exactly those (one number → one agent; unchecking mutes it, the pairing stays).

```bash
curl -s "$B/whatsapp" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN"
```
→ `{ numbers: [{id, label, mine, takenByOther}], hasSales, salesUrl }`

## GET /bundle  ·  POST /bundle
The whole agent as an Eve-style directory (`instructions.md`, `skills/<slug>/SKILL.md`, `knowledge/…`, `mcp.json`),
as JSON: `{ "layout": "eve", "files": [{ "path", "contentBase64" }] }`. `POST` takes the same shape and imports
it: `instructions.md` → prompt, `skills/x.md` or `skills/x/SKILL.md` → skills (a frontmatter is added when missing),
`knowledge/…` → files. Eve's `tools/`, `channels/`, `schedules/` are not executed and come back in `ignorado`.

```bash
curl -s "$B/bundle" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN" > agent.json
```

## PATCH / — connectors
`{ "connectors": { "google-drive": {} } }` grants the agent access to that account connector; `null` removes it. Drive also takes `files` (ids) and `clientWrite`. Owner only: `403` with a `gat_` token.

## PATCH / — tools per channel, bag
`{ "tools": { "canales": { "wa": { "identity_update": false } }, "gs": { "crm_buscar": false } } }` turns a tool off in one channel or everywhere (`true` turns it back on). `{ "bag": "MiniGhosty" | null }` = which token bag of its workspace it spends from; goes alone, Ghosty staff only.

## PUT /avatar
Raw image (`content-type: image/png|jpeg|webp`, ≤ 10 MB) or `{ "url": "https://…" }`. Stored at `img.ghosty.studio`, and written to every Teams where the agent is active. → `{ avatar, workspaces[] }`. Not with a `gat_` token.

## Photos in pages (`/i/{width}/{key}`)
Any photo at `img.ghosty.studio/<key>` (JPEG/PNG/WebP) is served resized at `https://www.ghosty.studio/i/{320|640|1280}/<key>`: WebP at that width, never larger than the original, `302` to the cached copy. In a page use `src=".../i/640/<key>"` + `srcset` with the three widths, `sizes`, `width`/`height`, `loading="lazy"`; the original only in a full-size viewer. Other widths → `400`. Not for WhatsApp (it does not follow redirects): there use the original link.

## DELETE /
Deletes the agent and its machines. Owner only (`403` for an editor or a `gat_` token); `409` if a workspace has it active (the message names it). `?fromWorkspace=1` turns it off in every Teams first, then deletes (owner or Ghosty staff). → `{ deleted: id, unbound?: [slug] }`.

## POST /token/rotate  ·  POST /token/revoke
Owner session only (`403` with a `gat_` token, an editor or a shared admin). `rotate` → `{ agentId, token }`: the new `gat_` token, shown ONCE; the old one stops working. `revoke` → `{ agentId, revoked: true, hadToken }`: the editor channel closes. On ACP engines both restart the relay and cut the turn in flight; `502` = it couldn't reach the box and nothing changed. CLI: `ghosty agents token rotate|revoke`.

## GET|POST|DELETE /memory
Rules its team taught it and its promos (the agent page → Memory). `GET` → `{ notes: [{ id, scope, content, source, createdAt, delivered }], promos: [{ id, title, details, imageUrl, validFrom, validUntil, active, live }] }` (`scope` `""` = every channel; `delivered: false` = the rule no longer fits in the turn and does not reach the agent: move old rules to the prompt; `live` = offered today, CDMX). `POST { content, scope?, replaces? }` → `{ note }` (`replaces` edits that rule; without `scope` it keeps its channel). `POST { promo: { id?, title?, details?, validFrom?, validUntil?, active?, imageUrl? } }` → `{ promo, created, warning? }` (`201` when created; with `id` only the given fields change). `DELETE { id }` → `{ deleted, kind: note|promo }`. Works with the `gat_` token too. CLI: `ghosty agents memory`.

## POST /transfer
Owner (or Ghosty staff) session, never `gat_`. `{ to: email, workspace?: their-slug, dryRun?, disconnect? }` hands the agent over with its box, memory and files → `{ kind: "transfer", to, workspace, workspaces, teams: { keep, drop }, warnings, transferred? }`. It keeps answering in the Teams workspaces where the new owner is a member (`teams.keep`), on the new owner's keys and balance; `disconnect: true` removes it from all of them. `{ workspace: slug|"none", dryRun?, force? }` moves it between your workspaces → `{ kind: "move", from, to, warnings, steps, failed }`. Always `dryRun: true` first and show it; `400` with a readable reason (no account, plan limit, model over the plan, @handle taken, busy box). CLI: `ghosty agents transfer`.

## GET|POST|DELETE /teams-schedule
A turn at a set time in a Ghosty Teams room or thread: it answers there as if mentioned. `GET ?workspace=slug` → `{ scheduled: [...] }`; `POST { workspace, channel, parentId?, text, dueAt (ISO) }` → `{ id, channel, parentId, dueAt }`; `DELETE { workspace, id }` → `{ ok }`. The agent must be active in that workspace's Teams and the caller a member; never with a `gat_` token (`403`). CLI: `ghosty schedule add|ls|rm <id> … --teams <ws>#<room>[/<thread>]`.

## Your conversations (`/api/v2/me/agents/{id}/…`, owner session, not `gat_`)
`GET /tasks` → `{ tasks: [{ id, kind: download|audio|video|captions, label, state: running|done|failed, startedAt, endedAt, elapsedMs, url?, error?, sessionId?, delivered, wakePending? }], running }`: background jobs from your personal chats, last 24 h (read-only; stop with `POST /conversations/{sid}/cancel`). CLI: `ghosty turns jobs <id>`.
`GET /schedule` → pending scheduled turns and recent runs; schedule and cancel per conversation (`/conversations/{sid}/schedule[/{id}]`). CLI: `ghosty schedule`.
`POST /conversations/{sid}/continue` → `{ id }` (new linked thread) · `POST …/model { value }` · `POST …/permission { id, optionId }` → `{ resuelto }` · `POST|DELETE …/share` → `{ compartida, slug }` (`/s/{slug}`) · `GET …/subagents` (SSE: `snapshot` first) · `POST …/subagents/{taskId}/stop`. CLI: `ghosty conversations continue|model|permission|share|subagents`.

## Editable docs (`/api/v2/me/docs/{id}`, account session with `files`)
The docs an agent delivers in a chat (link `/app/docs/{id}`). `GET [?v=n]` → `{ id, title, sessionId, agentId, version: { n, author, envelope }, latest, versions }` · `PUT { blocks }` → `{ versionId }` · `POST { restore: n }` → `{ versionId }` · `GET /export?format=pdf|md[&v=n]` (bytes) · `GET /check[?v=n&lang=es]` (NDJSON: `{total}` then `{id, hash, matches}` per block; offsets are inside each block's text) · `GET /tts?i=<block>[&s=<sentence>][&v=n]` (audio; `X-Seg-Count` = sentences in the block; `204` = no text). CLI: `ghosty me docs`.

## Workspace (not under /agents/{id})
`GET /api/v2/engines` → valid engines and models. `GET /api/v2/workspaces/{slug}/usage?days=14` → turns, tokens and no-balance messages per agent/day (owner or staff). `GET|POST /api/v2/workspaces/{slug}/bags`, `PATCH|DELETE …/bags/{bag}` (writes: staff). `POST /api/v2/workspaces/{slug}/renew {until}` and `…/rename {to}` (staff; `dryRun: true` first).

## POST /restart
→ `{ reiniciado: true }`. Cuts a running turn; disk survives. Only with `needsRestart: true`;
otherwise `409 restart_no_aplica` (pool engines load new config on the next turn by themselves).

## POST /try
Body: `{ "text": "…", "session"?: "a-z0-9_-", "reset"?: bool }`. One full turn to text, no stream,
up to 180 s. `session` (default `default`) keeps separate memories; `reset: true` forgets that
session first (with no `text` it only forgets). One turn at a time per session (`409 turno_en_curso`).
Works on every engine; consumes balance like any turn.

```bash
curl -s -X POST "$B/try" -H "Authorization: Bearer $GHOSTY_AGENT_TOKEN" \
  -H "Content-Type: application/json" -d '{"text":"¿Quién eres?","reset":true}'
```
→ `{ "text": "Soy Ghosty…", "error": null, "session": "default" }` · `502` if the turn failed with no text.

## Errors
`400` invalid body (message in `error`) · `404` unknown id/token · `405` wrong method ·
`409 restart_no_aplica` only on `POST /restart` for pool engines (they load new config on the next turn; only Ghosty · Lite and Goose restart). Files, skills, MCP, `GET`/`PATCH` work on every engine: the agent's **bundle** (`instructions.md`, `skills/`, `knowledge/`) lives in Studio (`storage: "bundle"`) and is seeded into the worker's cwd on each turn when it changed; on machines (`storage: "box"`) it is also written to `/data/agent` and `/data/work` ·
`413` too big · `502` saved but the machine did not take it (retry `POST /restart`).
