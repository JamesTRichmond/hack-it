# UniFi Network API — agent / plugin use cases

**Links to:** [UniFi baseline](../homelab-hardening/unifi-baseline.md)  
**Status:** guide written — console address and key location are UNKNOWN  
**API to use:** the local Network Integration API on your console. Header `X-API-KEY`.

## Purpose

Let an agent list sites, devices, and connected clients on the UniFi console you own, so "who is on the network?" does not require clicking through the UI.

Use this for home visibility. Do not use it as a scanner, and do not point it at a console you do not administer.

## Which API

Ubiquiti now ships an Integration API on the console. Prefer it over the older cookie/session controller API.

| Path | Auth | When |
| --- | --- | --- |
| `https://<console>/proxy/network/integration/v1/...` | Local key, header `X-API-KEY` | Agent on your LAN. This is the one to use. |
| `https://api.ui.com/v1/connector/consoles/{id}/proxy/network/integration/v1/...` | Cloud key | Only if you have already accepted official remote access. Not required for a homelab agent. |
| Legacy `/proxy/network/api/` or `:8443/api/` | Cookie session | Undocumented. Do not build a new agent on it. |

Create the local key in the console's Integrations (or Admins and Users → API Keys, depending on the Network application version). If the screen is missing, that application build does not expose this API yet. Stop and use the UI rather than scraping it.

Confirm the path on your console. Third-party writeups of this API disagree on the minimum Network version. The console's own Integrations page is the source of truth.

## Boundaries

- LAN only. No port forward to the console so an agent can reach it.
- The key is an environment variable or a secret store. It is never a file in this repo.
- The agent does not accept a console URL from a prompt. The URL is configured.
- Read tools: sites, devices, clients, device stats.
- Write tools stay unwired: device restart, port power-cycle, guest authorize, adopt, firewall changes. Those exist on the API and are out of scope until you allow one by name.
- The console certificate is often self-signed. Trust that cert or pin it. Do not leave TLS verification off in anything that runs unattended.

## Reads

Base: `https://<console>/proxy/network/integration/v1`

```bash
curl -sS --fail \
  --cacert "$UNIFI_CONSOLE_CA" \
  -H "X-API-KEY: $UNIFI_API_KEY" \
  -H "Accept: application/json" \
  "https://<console>/proxy/network/integration/v1/sites"
```

Then, with a `siteId` from that response:

| Question | Method and path |
| --- | --- |
| Who is connected? | `GET /sites/{siteId}/clients` |
| What gear is adopted? | `GET /sites/{siteId}/devices` |
| One device's latest stats | `GET /sites/{siteId}/devices/{deviceId}/statistics` (confirm the suffix in your console's spec if this 404s) |

Clients and devices are paginated (`offset`, `limit`). Loop until you have the full page set. Do not assume the first page is everyone.

A first-time setup on a trusted LAN may use `curl -k` once to see that the route exists. After that, pin the cert and drop `-k`.

Tool shape:

```json
{
  "name": "unifi_clients",
  "description": "List connected clients on the owner's UniFi site. Read-only.",
  "input": {
    "type": "object",
    "properties": {
      "siteId": { "type": "string", "description": "Site UUID from unifi_sites. Omit to use the configured default site." }
    },
    "additionalProperties": false
  }
}
```

## Writes that stay gated

Documented action routes include device actions (restart), port actions (power-cycle), and client actions (guest authorize). Do not wrap them. If you later allow one, the tool name should be the action (`unifi_restart_device`), the agent must show the device name, and you must confirm that call. A generic "unifi_write" tool is too easy to aim at the wrong object.

## Example agent prompts

- "List connected clients on the home site. Read-only. Flag anything with no name."
- "Which UniFi devices are adopted, and which are offline?"
- "Do not restart anything. Tell me if a device is offline and stop."

## Home-security use, without the extra product

A weekly read is enough to start: new MACs, clients on the IoT network that also show up on the trusted LAN, devices offline that should be up. Feed that into the utilization habit on the [UniFi baseline](../homelab-hardening/unifi-baseline.md). An agent that can only read cannot lock you out.

## Personal notes

| Fact | Your value |
| --- | --- |
| Console base URL | |
| Where the API key is stored (name of the secret, not the value) | |
| Default site id | |
| Date a read-only client list succeeded | |

## Sources

- Your console: Settings → Integrations, and the spec it exposes
- Path and header used by current Integration API clients: `X-API-KEY` and `/proxy/network/integration/v1/sites`, `/sites/{siteId}/clients`, `/sites/{siteId}/devices`
- Overview of local vs cloud connector vs legacy: [unifi-best-practices](https://github.com/uchkunrakhimow/unifi-best-practices)
