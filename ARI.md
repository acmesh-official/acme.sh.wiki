acme.sh implements **ACME Renewal Information** ([RFC 9773](https://www.rfc-editor.org/rfc/rfc9773.html)) automatically. **No flag, no opt-in, no configuration needed.** And if you do pass `--days` or `--valid-to`, your own schedule wins — unless the CA wants the cert renewed *sooner*.

If your CA exposes a `renewalInfo` endpoint in its ACME directory (Let's Encrypt, ZeroSSL, Sectigo, SSL.com, …), acme.sh will use it. If the CA does not, acme.sh falls back to the classic 30-day fixed-interval rule — behavior is identical to before.

## What it does

| What | When | Why |
|------|------|-----|
| 🔍 **Polls `suggestedWindow`** | Every cron run, before deciding to skip | Lets the CA shift renewal forward in case of an incident (key compromise, mass revocation) |
| 🎯 **Picks a random renewal time** inside the window | Right after a successful issuance/renewal | Disperses renewals across the network so all clients don't hit the CA at the same instant. Skipped when you pinned a schedule and the window is later than it |
| 🔄 **Updates the renewal time** | Every cron run, if renewal time is outside the CA's `suggestedWindow` | Adapt to CA requirements. A pinned schedule is only moved *earlier*, never later |
| 🔗 **Sends `replaces=<certID>`** in newOrder | On `--renew` | Lets the CA correlate the new order with the certificate it supersedes (RFC 9773 §5) |
| ↩️ **Retries without `replaces`** | If the CA returns `alreadyReplaced` or an ARI validation error | Robust against edge cases (switching CAs, retired issuers, parallel renewal) |
| 📢 **Display `explanationURL` in log and notify** | If the CA gives an explanation about the renew | Stay informed about renewals |

## When does the cert renew?

acme.sh renews when **any one** of these is true:

1. `--force` is given
2. The cached `Le_NextRenewTime` has passed (the classic 30-day fallback, also used when no ARI)

This means a CA can effectively command an early renewal across the entire `acme.sh` user base by shrinking the suggested window — useful for emergency incident response.

## ARI vs your own `--days` or `--valid-to`

If you never passed `--days` or `--valid-to`, the CA's window decides. That is the default, and the recommended setup.

If you did pass one of them, acme.sh treats that schedule as pinned:

| Situation | What happens |
|---|---|
| Nothing pinned | The ARI window decides |
| Nothing pinned, CA has no ARI | Classic 30-day interval (`DEFAULT_RENEW`) |
| Pinned, ARI wants to renew **later** | ARI is ignored, your schedule stands |
| Pinned, ARI wants to renew **earlier** | ARI wins, so an emergency renewal still gets through |
| Pinned with a fixed-date `--valid-to` | ARI is skipped entirely: such a cert is not renewed automatically at all |

`--days` and `--valid-to` are only saved to the domain conf when you actually pass them — the built-in 30-day default is never written there. That is how acme.sh tells "the user asked for this" apart from "nobody said anything".

To turn ARI off completely, set `NO_ARI=1` in `~/.acme.sh/account.conf`, in the environment, or in the CA's `ca.conf`:

```sh
NO_ARI=1
```

Renewal then follows `Le_NextRenewTime` alone. A renewal time ARI already wrote is not rewound by this: force one renewal to recompute it.

```sh
acme.sh --renew -d example.com --force
```

## Why this matters

Short-lived certificates (Apple's 47-day proposal, Let's Encrypt's shortlived profile, etc.) are coming. With shorter lifetimes, fixed-interval renewal becomes brittle:

- A 7-day cert with a 30-day fixed renewal interval would always be expired
- All clients renewing at the same offset would hammer the CA
- Emergency revocations need a way to push the renewal time forward

ARI solves all three. The CA gets full control of *when* to renew; clients just follow its hints.

## How to inspect

The chosen next-renewal time is saved in the domain conf as `Le_NextRenewTimeStr`:

```sh
acme.sh --info -d example.com
# Look for: Le_NextRenewTimeStr=...
```

To see the live ARI window the CA is currently advertising, run with `--debug 2`:

```sh
acme.sh --renew -d example.com --debug 2 2>&1 | grep -i 'ARI suggestedWindow'
```

Example output:
```
[INFO] ARI suggestedWindow: 2026-05-06T19:48:34Z to 2026-05-08T14:59:23Z
[INFO] Next renewal time picked from ARI window: 2026-05-07T16:57:49Z
```

## Internals

- **certID** for ARI requests is computed per RFC 9773 §4.1 as `base64url(AKI) + "." + base64url(Serial)` of the existing certificate.
- **Window pick** is `start + (current_epoch % window_size)`. This is intentionally pseudo-random across clients (different cert issuance moments → different offsets) without needing crypto-grade randomness, and it is the same simple "use current time as entropy" pattern acme.sh already uses for cron randomization.
- **Failure handling**: any failure mode (ARI 404, network error, malformed response, CA does not support ARI) cleanly falls back to the original fixed-interval `Le_NextRenewTime` logic. ARI is a strict enhancement.

## Relationship to other features

- **Compatible with all validation modes**: webroot, standalone, alpn, DNS API, DNS manual, [DNS persist](https://github.com/acmesh-official/acme.sh/wiki/DNS-persist-mode). ARI only changes *when* renewals happen, not *how* they validate.
- **Compatible with `--days` and `--valid-to` / `--valid-from`** ([Validity](https://github.com/acmesh-official/acme.sh/wiki/Validity)): an explicit schedule is pinned — ARI can pull it forward but never push it back, and a fixed-date `--valid-to` opts out of ARI entirely. See the section above.
- **Compatible with `--cert-profile`** ([Profile selection](https://github.com/acmesh-official/acme.sh/wiki/Profile-selection)): independent.

## CAs known to support ARI

- ✅ Let's Encrypt
- ✅ ZeroSSL (when ACME server returns `renewalInfo`)
- Check your CA's directory — if it has a `"renewalInfo"` field, ARI is on.

```sh
curl -s https://acme-v02.api.letsencrypt.org/directory | grep renewalInfo
```

## Spec reference

Full normative reference: [RFC 9773 — Automated Certificate Management Environment (ACME) Renewal Information (ARI) Extension](https://www.rfc-editor.org/rfc/rfc9773.html)

Key sections:
- §4.1 — certID computation
- §4.2 — `suggestedWindow` shape and `explanationURL`
- §4.3 — polling and `Retry-After`
- §5 — newOrder `replaces` field
- §7.4 — `alreadyReplaced` error code
