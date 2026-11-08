# Pi-hole API — agent / plugin use cases

**Links to:** [Pi-hole + Unbound](../homelab-hardening/pihole-unbound.md)  
**Status:** guide written — no Otter Creek host is filled in  
**API generation:** Pi-hole v6. Session login, not a permanent bearer token.

## Purpose

Let an agent on your LAN answer "what is blocked?" and "what just resolved?" against the Pi-hole you own. List edits stay a confirmed action.

The authoritative route list is the OpenAPI your own Pi-hole serves at `http://<pihole-lan-ip>/api/docs` (or `https://`). A public render of the development branch is at [ftl.pi-hole.net/master/docs](https://ftl.pi-hole.net/master/docs/). Prefer the copy on your instance. It matches your version.

## Boundaries

- Owned instance only. The agent reaches it over the LAN, not through a port forward.
- Read tools may run unattended.
- Any write (allow, deny, disable blocking, change upstream DNS) requires an explicit yes in the same conversation. Upstream DNS is not an agent task. A wrong write silently turns off Unbound.
- Store an **app password**, not the web login password. Create it in the Pi-hole settings. It still works when the web password has 2FA.
- Do not commit the password, the session id, or a screenshot of either.
- If no web password is set, the API may be open to anyone who can reach the host. Set a password before any agent is allowed to call it.

## Authentication

`POST /api/auth` with a JSON body. Use the app password in `password`. There is no long-lived API key.

```bash
curl -sS -X POST "http://<pihole-lan-ip>/api/auth" \
  -H "content-type: application/json" \
  -d "{\"password\":\"$PIHOLE_APP_PASSWORD\"}"
```

A successful body contains `session.sid` and `session.csrf`, plus a `validity` in seconds. The session slides forward on use.

Send the sid on later requests in the header `X-FTL-SID`. That is the right choice for an agent. The other supported placements are the `sid` query parameter (URL-encoded), a JSON field `sid`, or a `sid` cookie. The cookie form also needs the header `X-FTL-CSRF`.

```bash
curl -sS "http://<pihole-lan-ip>/api/dns/blocking" \
  -H "X-FTL-SID: $PIHOLE_SID"
```

End the session when the agent is finished. Use the logout shown in your local `/api/docs` (auth section) rather than leaving a sid in a shell history.

## Reads an agent should have

| Question | Where to look | Notes |
| --- | --- | --- |
| Is blocking on? | `GET /api/dns/blocking` | Documented. Returns a JSON `blocking` flag. |
| What is on the domain lists? | `GET /api/domains` | Documented. `401` means you forgot the sid. |
| Summary counts, recent queries | Routes listed in your `/api/docs` | Do not hard-code a path from memory across versions. Point the tool at the OpenAPI operation for summary and for queries. |

Tool shape for a read-only agent:

```json
{
  "name": "pihole_status",
  "description": "Read blocking state on the owner's Pi-hole. No changes.",
  "input": { "type": "object", "properties": {}, "additionalProperties": false }
}
```

The tool's code holds `PIHOLE_BASE_URL` and `PIHOLE_APP_PASSWORD` in the environment, logs in, calls `GET /api/dns/blocking`, and discards the sid. It does not accept a URL from the prompt. A prompt-supplied URL is how a tool gets aimed at a Pi-hole that is not yours.

## Writes that stay gated

| Action | Why it is gated |
| --- | --- |
| Add or remove a domain | Easy to allow a tracker, or to block a name you needed |
| Turn blocking off | Forgets to turn it back on |
| Change upstream DNS | Breaks the Unbound design if it adds any server besides `127.0.0.1#5335` |

Pattern: the agent shows the exact domain and list type, you say yes, then one call. Discover the request body in `/api/docs` on your version and paste that example into the tool. Do not guess the JSON.

## Example agent prompts

- "Is blocking on? Use only the Pi-hole status tool."
- "How many queries were blocked today? Read the summary operation from this instance's API docs. Do not change anything."
- "This site failed to load. Show recent queries for that domain. Do not allowlist it unless I say yes."

## Plugin note

A browser companion is optional and weaker than DHCP. Prefer the network-wide DNS in the Pi-hole guide. A plugin that calls this API should use the same app password and the same read/write split. It should not ship with a default password.

## Personal notes

| Fact | Your value |
| --- | --- |
| Base URL on the LAN | |
| Where the app password is stored (name of the secret, not the value) | |
| Date a read-only status call succeeded | |

## Sources

- [Authentication](https://docs.pi-hole.net/api/auth/) — `POST /api/auth`, header `X-FTL-SID`, cookie plus `X-FTL-CSRF`
- [API overview](https://docs.pi-hole.net/api/) — `GET /api/dns/blocking`, `GET /api/domains`
