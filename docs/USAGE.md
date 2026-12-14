# Usage

## The commands

Exchange credentials — the original four:

```bash
oh-cred list                                   # inventory — never shows secrets
oh-cred run <hub> <org> <user> -- <command>    # run command with HZN_* set
oh-cred verify [--force] <hub> <org> <user>    # test one credential against its own hub
oh-cred verify-all                             # test every stored credential
oh-cred state                                  # open circuit breakers / back-offs
oh-cred reset <hub> [<org> <user>]             # clear breaker state
```

Seal material and wifi PSKs, which live outside the `oh/hubs/` tree and use their
own roles ([Seal material](#seal-material), [Wifi PSKs](#wifi-psks)):

```bash
oh-cred seal-list                              # hubs with stored seal material
oh-cred seal-status <hub>                      # is that hub's bao sealed?
oh-cred unseal <hub>                           # unseal it using the stored shares
oh-cred wifi-list                              # stored networks, slug → SSID
oh-cred wifi-run <slug> -- <command>           # run command with WIFI_SSID/WIFI_PSK
```

No command in either group prints a secret.

## Running commands

`run` is the workhorse. Everything after `--` executes with `HZN_ORG_ID`,
`HZN_EXCHANGE_USER_AUTH`, `HZN_EXCHANGE_URL`, and `HZN_FSS_CSSURL` set:

```bash
oh-cred run hub-a myorg admin -- hzn exchange node list -o myorg
oh-cred run hub-a root  root  -- hzn exchange org list
oh-cred run hub-b myorg admin -- hzn mms status
```

Wrap a whole script rather than exporting variables into your shell:

```bash
oh-cred run hub-a myorg admin -- ./hzn-css-sync.sh 2.32.0-1803
```

Need several commands? Wrap a shell, so the secret still dies with one process:

```bash
oh-cred run hub-a myorg admin -- bash -c '
  hzn exchange node list -o myorg
  hzn exchange service list -o myorg
'
```

### Acting on a different org

Some operations need a credential from one org acting on another. Override inside
the command and org-qualify the username **by expansion**, so the password is
never retyped:

```bash
oh-cred run hub-a root root -- bash -c '
  export HZN_ORG_ID=myorg
  export HZN_EXCHANGE_USER_AUTH="root/$HZN_EXCHANGE_USER_AUTH"
  hzn exchange node list -o myorg'
```

Prefer a credential whose org already matches the target — it avoids
qualification entirely.

## Verifying

```bash
$ oh-cred verify-all
  hub-a      acme/admin           org-admin  OK (HTTP 200)
  hub-a      myorg/admin          org-admin  OK (HTTP 200)
  hub-a      root/root            superuser  OK (HTTP 200)
  hub-b      myorg/admin          org-admin  OK (HTTP 200)
  hub-c      examples/alice       org-user   OK (HTTP 200)
```

| Result | Meaning | Action |
|---|---|---|
| `OK (200)` | valid and authorised | none |
| `OK (403)` | **valid**, lacks rights for that endpoint | none — normal for node credentials |
| `REJECTED (401)` | password wrong or account gone | rotate or remove |
| `UNREACHABLE` | endpoint down or unroutable | network problem, not a credential problem |

Exit is non-zero if anything failed, so it drops into a health check directly:

```bash
oh-cred verify-all || echo "credential problem — investigate"
```

Run it on a schedule. A credential that stops working is otherwise invisible
until something needs it, which is reliably the worst moment.

## Adding, renaming and deleting credentials

`oh-cred` itself is read-only — deliberately. Adding, renaming and deleting
credentials are vault-admin operations done with the `bao` CLI under a human
admin token, never through `oh-cred`:

```bash
export BAO_ADDR=https://127.0.0.1:8200
export BAO_CACERT=/opt/openbao/tls/tls.crt
bao login -method=userpass username=admin
```

Paths follow the schema in [ARCHITECTURE](ARCHITECTURE.md): exchange
credentials live at `oh/hubs/<hub>/users/<org>/<user>`, hub endpoints at
`oh/hubs/<hub>/meta`, seal material at `oh/seal/<hub>` and wifi PSKs at
`oh/wifi/<slug>`. For bulk moves between vaults use
[scripts/transfer.sh](../scripts/transfer.sh); for seal and wifi entries use
[scripts/import-seal.sh](../scripts/import-seal.sh) and
[scripts/import-wifi.sh](../scripts/import-wifi.sh) (see
[Seal material](#seal-material) and [Wifi PSKs](#wifi-psks) below).

### Add a credential

Worked example — a new user in org `ieam-cloud` on hub `hub-a` (substitute
your hub/org/user). If the hub is new, write its metadata first (same fields
as `scripts/import-allcreds.sh` writes):

```bash
bao kv put oh/hubs/hub-a/meta \
  exchange_url="https://hub-a.example.com/edge-exchange/v1" \
  css_url="https://hub-a.example.com/css/" \
  agbot_url="https://hub-a.example.com/agbot/" \
  fdo_url="https://hub-a.example.com/fdo/api"
```

Prompt for the password (never a command-line argument — history and `ps`
are exactly what the tool exists to keep secrets out of) and pipe the JSON
in on stdin, the same pattern `scripts/import-wifi.sh` uses:

```bash
ORG=ieam-cloud; USER=admin   # the Exchange account, e.g. admin
read -r -s -p "Password for $ORG/$USER: " PW; echo
printf '{"username":%s,"password":%s}' \
  "$(printf '%s' "$USER" | jq -Rs .)" \
  "$(printf '%s' "$PW"    | jq -Rs .)" \
  | bao kv put "oh/hubs/hub-a/users/$ORG/$USER" -
unset PW
```

Then set the KV v2 custom metadata. `oh-cred list`/`verify` read `role`
from it (without it you get `role=-`), and `hub`/`org`/`exchange_url` are
what make the credential self-verifying — this mirrors `write_cred` in
`scripts/import-allcreds.sh`:

```bash
bao kv metadata put \
  -custom-metadata="hub=hub-a" \
  -custom-metadata="org=$ORG" \
  -custom-metadata="role=org-admin" \
  -custom-metadata="exchange_url=https://hub-a.example.com/edge-exchange/v1" \
  -custom-metadata="imported_at=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  "oh/hubs/hub-a/users/$ORG/$USER"
```

`role` is one of `superuser` (`root/root`), `hub-admin`, `org-admin`,
`org-user`, `node` (a device token — `verify` then probes the node endpoint
instead of the user endpoint).

Finish by proving it works, in this order:

```bash
oh-cred list                                        # hub/org/user + role show up
oh-cred verify hub-a ieam-cloud admin               # OK (HTTP 200)
oh-cred run hub-a ieam-cloud admin -- hzn exchange node list -o ieam-cloud
```

### Rename a hub or an organisation

A rename moves vault paths (and their custom metadata); it does not change
anything in the Exchange — the org name, username and password upstream are
untouched, and the credential keeps working. Copy first, verify, and only
then delete the old path (see [Deleting](#delete-a-credential-org-or-hub)).

Copy a credential through a pipe so the value is never printed — the pattern
`scripts/transfer.sh` uses. Renaming an org (example: `unh` → `unh-iol` as an
*org* name under hub `hub-a`) means moving every user under it:

```bash
HUB=hub-a; OLD_ORG=unh; NEW_ORG=unh-iol
for USER in $(bao kv list -format=json "oh/hubs/$HUB/users/$OLD_ORG" | jq -r '.[]' | tr -d /); do
  bao kv get -format=json "oh/hubs/$HUB/users/$OLD_ORG/$USER" | jq -c '.data.data' \
    | bao kv put "oh/hubs/$HUB/users/$NEW_ORG/$USER" -
  # re-put the full custom metadata with the corrected org= value
  bao kv metadata put \
    -custom-metadata="hub=$HUB" -custom-metadata="org=$NEW_ORG" \
    -custom-metadata="role=org-admin" \
    -custom-metadata="exchange_url=<same exchange_url as before>" \
    -custom-metadata="imported_at=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    "oh/hubs/$HUB/users/$NEW_ORG/$USER"
done
oh-cred verify <hub> unh-iol <user>   # verify every copied credential
```

Renaming a *hub* (the usual case — `unh` and `unh-iol` are hub names in this
fleet's vault) is the same move at the `oh/hubs/<hub>/` prefix: copy `meta`
and every `users/<org>/<user>`, rewriting `hub=` (and the `exchange_url=` if
the hub moved) in each credential's custom metadata. Two things do **not**
follow a hub rename automatically:

- The per-hub AppRole: provision the new `llm-<new-hub>-ro` role/policy and
  `$APPROLE_DIR/llm-<new-hub>-ro.env` file first (see
  [Granting an AI agent access](#granting-an-ai-agent-access) and
  `policies/llm-hub-ro.hcl.tmpl`), or consumers using that hub's AppRole
  will fail until it exists. Verifying with your admin token works meanwhile.
- Local breaker state on each host is keyed by hub/org/user name; a stale
  `SUSPECT` flag under the old name is harmless, and `oh-cred reset <new-hub>`
  clears state under the new name if one appears.

Also rename any hub-named host artefacts you control (AppRole files,
per-hub policies under `policies/`, references in scripts/docs). The
`oh/seal/<hub>` entry for the hub's own vault is a separate tree — rename it
the same copy/verify/delete way if the hub name itself changed.

### Delete a credential, org or hub

Do not delete on the evidence of a `401` alone — that is how a live
credential gets thrown away (see [RATIONALE](RATIONALE.md)). Confirm with
`oh-cred verify` against the hub the credential belongs to, and that no
consumer still needs it, then delete in two stages:

```bash
# 1. Soft-delete first if there is any doubt: the latest version becomes
#    unreadable but stays recoverable (bao kv undelete / rollback).
bao kv delete oh/hubs/<hub>/users/<org>/<user>

# 2. Permanent: destroys every version and the metadata. Irreversible.
bao kv metadata delete oh/hubs/<hub>/users/<org>/<user>
```

For a whole org or hub, list first (`bao kv list oh/hubs/<hub>/users/<org>`,
`bao kv list oh/hubs`), delete each credential as above, delete the hub's
`meta` last, and retire the per-hub AppRole/policy/`llm-<hub>-ro.env` if the
hub itself is being retired. Finish on the consuming host:

```bash
oh-cred reset <hub> <org> <user>   # clear the local breaker flag, if any
oh-cred list                       # confirm the entry is gone
```
## Granting an AI agent access

This is what the tool is for. Three steps:

**1. Give the agent its own role.** Never share one with a human or another tool —
per-role scoping is what makes revocation and audit meaningful.

```bash
bao write auth/approle/role/llm-<hub>-ro \
  token_policies="llm-<hub>-ro" token_ttl=1h token_max_ttl=4h
```

**2. Scope it to the minimum.** A read-only policy for one hub. An agent working
on hub A should be structurally unable to read hub B's secrets — and you should
confirm that by testing the denial, not by reading the policy.

**3. Tell it the sanctioned path, and to stop rather than improvise.** Put this
in `CLAUDE.md`, `AGENTS.md`, or your agent's equivalent:

```markdown
## Credentials

All credentials live in Bao. Reach them only through `oh-cred`:

    oh-cred run <hub> <org> <user> -- <command>

`oh-cred run` injects the secret into the child process. It is never printed.
**There is deliberately no mode that displays a password** — that is the point of
the tool, not an oversight. Do not add a `--show` flag and do not work around it
with `bao kv get`.

Do not search for secrets in `*.env` files, `/etc/environment`, `docker inspect`,
or shell configs. If `oh-cred` cannot supply what you need, say so and stop.
```

That last instruction matters more than it looks. An agent with no sanctioned
path will invent one, and its improvisation optimises for *finding* the secret,
not for protecting it. See RATIONALE §4.

## When a credential fails

A refused credential is marked `suspect` and is **not** re-tested on later runs:

```
  unh   examples/joewxboy   -   SUSPECT (HTTP 401 since 2026-08-21T10:00:00Z, not retried)
```

It still counts as a fault wherever it is reported — it just stops generating
traffic. This matters because `unh-iol` deny-lists an IP after too many 4xx, and
a stale credential re-checked on every run is what earns the block. Once blocked
everything returns `000`, including the check that would have told you the
credential was stale.

```bash
oh-cred state                              # what breakers are open
oh-cred verify --force unh examples joewxboy   # re-test after fixing something
oh-cred reset unh examples joewxboy        # clear one credential's flag
oh-cred reset unh                          # clear a hub's flag and back-off
```

A hub that returns `000` is put in a back-off window — 6h by default, set
`OH_CRED_BLOCK_COOLDOWN` (seconds) to change it — during which its credentials
are skipped without a request.

**Do not "just check again" against a hub that is blocking you.** Repeated
probing is the cause, not the diagnostic.

## Seal material

A hub's own OpenBao seals on every restart (Shamir, file storage, no native
auto-unseal). Storing the shares here means a reboot is survivable and the key
is not sitting in `/tmp` on the host it protects.

```bash
oh-cred seal-list                # hubs with stored seal material (no secrets)
oh-cred seal-status edge1        # is that hub's bao sealed right now?
oh-cred unseal edge1             # unseal it using the stored shares
```

`unseal` checks the seal state *before* reading the key, so an already-open vault
costs no secret read and generates no audit entry for one. The share is POSTed on
stdin, never as an argument, and is never printed.

Storing material (human only — the AppRoles are read-only and cannot write):

```bash
bao login -method=userpass username=admin
bash scripts/import-seal.sh edge1 http://192.168.50.85:8200 /tmp/edge1-keys.json
shred -u /tmp/edge1-keys.json
```

## Wifi PSKs

```bash
oh-cred wifi-list                                   # slug → SSID, no secrets
oh-cred wifi-run pit-of-despair -- some-command     # WIFI_SSID / WIFI_PSK exported
```

Entries are keyed by a lowercase slug because real SSIDs contain spaces; the true
SSID rides in the secret, so the child process gets the exact string a supplicant
needs.

```bash
bao login -method=userpass username=admin
bash scripts/import-wifi.sh pit-of-despair 'Pit of Despair' 'rpi-*,edge1,edge2'
# prompts for the PSK; never takes it as an argument
```

## Anti-patterns

**Don't** capture the credential into your own shell:

```bash
export HZN_EXCHANGE_USER_AUTH=$(...)     # now it is in your shell, your history,
                                         # and every child process you spawn
```

**Don't** add a flag to print a value. If you want one, what you actually want is
an admin login to the vault — a separate, audited act.

**Don't** write a credential to a file "just for this script." Wrap the script in
`oh-cred run` instead.

**Don't** assume a `401` means expired. Check you are pointed at the hub the
credential belongs to. Two hubs with the same org names is the single most common
source of confusion in a multi-hub fleet, and this exact mistake has caused a
misdiagnosis and an unnecessary deletion. `oh-cred verify` reports the endpoint it
tested against for precisely this reason.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `AppRole login failed` | vault sealed (after a reboot, if auto-unseal is off), or the role file is unreadable |
| `cannot read oh/hubs/...` | the token's policy does not cover that hub — usually correct behaviour |
| Every command fails after a reboot | vault is sealed; unseal it or enable auto-unseal |
| `verify` says `UNREACHABLE` | the hub endpoint is down or unroutable — the credential is untested, not bad |
| Vault refuses all requests | audit device cannot write (fail-closed) — check disk space |

Check vault state:

```bash
BAO_ADDR=https://127.0.0.1:8200 BAO_CACERT=/opt/openbao/tls/tls.crt bao status
```
