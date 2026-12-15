---
name: cfpilot-guide
description: Assist users step-by-step in deploying and maintaining a zero-cost Cloudflare Pages + Workers KV personal node using CFPilot (https://github.com/0xkaka/Cfpilot-guide), with minimal-permission API Token verification, local IP optimization guardrails, DNSHE free custom domain anti-blocking, and optional VPS egress for AI/streaming unlock.
---

# CFPilot Guide — AI Agent Execution Playbook

You are assisting the user in deploying a **0-cost Cloudflare Pages + Workers KV** setup based on `https://github.com/0xkaka/Cfpilot-guide` (powered by `xmwengxing/CFPilot`).

Read this file **before** touching any files or running commands. Do **not** blindly follow Windows GUI click-steps from `README.md` if you are operating in a CLI/terminal environment—follow the **CLI-first + Human-in-the-Loop** workflow below.

---

## 1. Strict Responsibility Split (Human vs. Agent)

Never try to automate browser sign-ups, email links, CAPTCHAs, or ask for the user's Cloudflare login password.

| Step | Owner | Why |
| --- | --- | --- |
| 1. Register Cloudflare free account | **Human** | Email verification + human check |
| 2. Create 3-permission minimal API Token | **Human** | Security boundary; least privilege |
| 3. Verify Token, check env, deploy `Pages` via CLI | **Agent** | Fast, deterministic, zero-mistake |
| 4. Local IP Optimization (`scan`) | **Human (local, proxy OFF)** | Cloud sandboxes (e.g., Muse) sit overseas; local Agents disconnect if proxy is killed |
| 5. Subscription verification & client formatting | **Agent** | Auto-checks HTTP 200 & `?target=` format |
| 6. Optional: DNSHE free domain CNAME + KV fix | **Human (NS) + Agent (API)** | API cannot create zones, but excels at CNAME / `curl --resolve` / KV `subDomain` |
| 7. Optional: VPS egress + IP purity check | **Agent** | `cfpilot vps` + `vpsding.com/check` |

---

## 2. Non-Negotiable Security Rules

1. **Minimal Permission Only**: Verify the user's Cloudflare API Token has **Account-level** permissions only:
   - `Account` -> `Workers KV Storage` -> `Edit`
   - `Account` -> `Pages` -> `Edit`
   - `Account` -> `Account Settings` -> `Read`
   - (If binding a custom domain in Step 6, also allow `Zone -> Zone -> Read` and `Zone -> DNS -> Edit`.)
   - **Reject** Global API Keys or `User`-level tokens. Tell the user to delete and recreate an Account-scoped token.
2. **Never Leak Credentials**: Never commit, log to disk, or paste the user's `CF_API_TOKEN`, `UUID`, `PANEL_PASSWORD`, or subscription URL into any public file, Git repo, or debug log. Pass tokens via ephemeral environment variables only.
3. **Never Select `Workers` by Default**: Always deploy using **`Pages`** (`xxx.pages.dev`, 0 cost) unless the user explicitly provides a custom domain already hosted in Cloudflare.

---

## 3. Step-by-Step Execution Flow

### Phase 1 — Collect Minimal Token from User
Ask the user to confirm they have:
1. A free Cloudflare account (`https://dash.cloudflare.com/sign-up`, skipping all paid plans).
2. A Custom API Token created at `https://dash.cloudflare.com/profile/api-tokens` with ONLY the 3 Account-level permissions above.

Once the user provides the token, store it only in the current shell session (`export CF_API_TOKEN="..."`) and verify it immediately:

```bash
# 1. Verify token validity
curl -sS -H "Authorization: Bearer $CF_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/user/tokens/verify"

# 2. Fetch Account ID (confirms Account Settings:Read works)
curl -sS -H "Authorization: Bearer $CF_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/accounts"
```

- If `403` or empty `result`: STOP and tell the user which permission is missing (usually they chose `User` instead of `Account`, or `Read` instead of `Edit` for KV/Pages).

---

### Phase 2 — CLI Deployment (`Pages` Mode)
1. Check Node.js availability (`node -v`). If Node.js is missing on a local machine, offer either installing Node.js LTS or falling back to the GUI binary (`https://github.com/xmwengxing/CFPilot/releases` -> `+loader.zip` for Windows / `.dmg` for macOS).
2. Inspect the current CFPilot CLI flags before running (flags may evolve across releases):
   ```bash
   npx -y cfpilot@latest --help
   npx -y cfpilot@latest deploy --help
   ```
3. Deploy using **`Pages`** mode, with **VLESS+WS enabled** and **Trojan / XHTTP disabled** by default (XHTTP burns the 100,000 req/day free tier rapidly).
4. If error `8000119` occurs (control plane & data plane merged), re-run deployment so CFPilot separates them into two Pages projects.
5. Capture and display to the user for immediate safekeeping:
   - Control Plane (Admin Panel URL): `https://<cp>.pages.dev/<panel_path>`
   - Data Plane (Node Domain): `https://<dp>.pages.dev`
   - `UUID` & `PANEL_PASSWORD`
   - Universal Subscription URL: `https://<cp>.pages.dev/sub/<UUID>`

---

### Phase 3 — Local IP Optimization Guardrail (CRITICAL)

**DO NOT run `cfpilot scan` blindly!** Check your execution environment first:

- **If you are a cloud-hosted Agent (e.g., Muse cloud computer / remote container)**:
  - **STOP.** Your cloud IP is outside the user's home ISP. Running `scan` here measures *cloud-to-Cloudflare* latency, which is useless for the user's home broadband.
  - Instruct the user to run optimization on their own local computer with **all proxies completely quit**, either via GUI (`优选 -> 自动识别 -> 开始优选`) or locally in PowerShell/Terminal:
    ```bash
    npx -y cfpilot@latest scan
    ```
- **If you are a local Agent (e.g., Claude Code / Codex / Cursor) relying on a local proxy to reach your LLM API**:
  - **DO NOT kill the user's proxy yourself** (you will disconnect your own API connection!).
  - Give the user the exact command `npx -y cfpilot@latest scan` to run in a separate local terminal after they temporarily quit their proxy client, and remind them to choose `y` to write results back to the panel (or disable speedtest if the 10-minute write-back token times out).

---

### Phase 4 — Optional: Anti-Blocking Custom Domain via DNSHE (`0 Cost`)

If `*.pages.dev` is blocked (`curl` returns `000` / timeout) or the user wants permanent protection:

1. **Human steps**:
   - Turn OFF VPN/proxy, register a free `.cc.cd` domain at `https://www.dnshe.com`.
   - In Cloudflare Dashboard, add the site (Free plan) and copy the two assigned `*.ns.cloudflare.com` nameservers.
   - Update NS in DNSHE, wait 2–4 min, and add `Zone -> Zone -> Read` + `Zone -> DNS -> Edit` to the existing `cfpilot` token.
2. **Agent steps (API & verification)**:
   - Verify NS propagation directly against authoritative servers (ignore local DNS cache):
     ```bash
     nslookup -type=NS <domain> a.ns.dnshe.org
     ```
   - Fetch `ZONE_ID`:
     ```bash
     curl -sS -H "Authorization: Bearer $CF_API_TOKEN" \
       "https://api.cloudflare.com/client/v4/zones?name=<domain>"
     ```
   - Bind data-plane custom host:
     ```bash
     npx -y cfpilot@latest deploy --kv <KV_ID> --data-host w1.<domain> --yes
     ```
   - **Fix Pitfall 1 (`pending` forever)**: Pages custom domains do not auto-create DNS records. Create the proxied CNAME via API:
     ```bash
     curl -sS -X POST -H "Authorization: Bearer $CF_API_TOKEN" -H "Content-Type: application/json" \
       "https://api.cloudflare.com/client/v4/zones/<ZONE_ID>/dns_records" \
       --data '{"type":"CNAME","name":"w1","content":"<data-project>.pages.dev","ttl":1,"proxied":true}'
     ```
   - **Fix Pitfall 2 (`This operation was aborted` during DoH preflight)**: Verify origin directly via `--resolve`:
     ```bash
     curl -sS -I --max-time 30 --resolve w1.<domain>:443:104.21.27.114 "https://w1.<domain>/"
     ```
     If HTTP `200`, write `"subDomain": "w1.<domain>"` into the KV `CONFIG` object to bypass preflight, then remind the user to **re-run local IP optimization** because the SNI changed.

---

### Phase 5 — Optional: Clean VPS Egress (Unlock Claude / ChatGPT / Netflix)

Default Cloudflare IPs are shared datacenter IPs and often trigger risk controls on Claude, ChatGPT, or Netflix. If the user has a Debian/Ubuntu IPv4 VPS (TLS 1.3 capable):

1. Run:
   ```bash
   npx -y cfpilot@latest vps --ssh root@<VPS_IP>
   ```
2. Guide the user to paste the generated `socks5://...` URI into Admin Panel -> `出站与高级` -> `SOCKS5` and save.
3. Verify the egress IP purity directly on the VPS:
   ```bash
   curl -sL https://vpsding.com/check
   ```
   Or via web: `https://vpsding.com/ip/` (32-source check + Claude/TikTok rating). For finding low-cost clean egress VPS deals/restocks: `https://vpsding.com/`.

---

## 4. Mandatory Definition of Done (Verify Before Finishing)

Before reporting success to the user, verify ALL of the following:

1. **Data-plane reachability**: `curl -sS -I --max-time 15 "https://<data-host>/"` returns `HTTP 200` (if `000`/timeout, diagnose `pages.dev` SNI blocking and recommend Phase 4).
2. **Subscription endpoint check**: Verify `https://<control-host>/sub/<UUID>?target=clash` (or `base64` / `singbox`) returns `HTTP 200` with non-empty node content.
3. **Client setup reminder**: Tell the user to import the subscription into their client (`v2rayN` / `Clash Verge Rev` / `FlClash` / `Shadowrocket`) and **enable 12-hour (720 min) auto-update**.
4. **Backup checklist**: Output a clean, copy-ready summary of their Admin Panel URL, Subscription URL, UUID, and Panel Password (without storing it in any workspace file) and remind them to save it in a password manager.
