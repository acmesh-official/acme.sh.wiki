# Change the key length or other settings of a cert

`--renew` (and the cron job) re-runs the issue with the settings saved by
the last `--issue`. It takes no new options: `acme.sh --renew --keylength
ec-384` does not change the key length. Editing the domain conf file
(`Le_Keylength=...`) by hand is not supported.

To change the key length, or any other issue option, run `--issue` again
with the new options and `--force`. This re-issues the same cert in place,
with a new key. Nothing needs to be revoked: the old cert stays valid
until it expires. Revoke it only if its key leaked.

## 1. See what is saved

```sh
acme.sh --info -d example.com          # RSA cert
acme.sh --info -d example.com --ecc    # EC cert
```

## 2. Issue again

`--issue` saves the options of its own command line. Hooks and the other
issue options left out are cleared, so repeat every option of the first
`--issue`, and change only what you want to change:

```sh
acme.sh --issue -d example.com -d www.example.com \
  --dns dns_cf \
  --keylength ec-384 \
  --force
```

Repeat these if you used them:

- all the `-d` domains
- the validation mode: `-w`, `--dns`, `--standalone`, ...
- `--server`
- `--challenge-alias` / `--domain-alias`
- `--pre-hook`, `--post-hook`, `--renew-hook`
- `--always-force-new-domain-key`
- `--preferred-chain`, `--cert-profile`
- `--valid-from`, `--valid-to`
- `--extended-key-usage`, `--local-address`

## 3. Install and deploy the new cert

The `--install-cert` settings and the deploy hooks stay saved and run on
every later renewal, but `--issue` does not run them. Run them once. Both
commands save their options again, so give all of them, as before:

```sh
acme.sh --install-cert -d example.com --ecc \
  --key-file /path/to/key.pem \
  --fullchain-file /path/to/fullchain.pem \
  --reloadcmd "systemctl reload nginx"

acme.sh --deploy -d example.com --ecc --deploy-hook <your hooks>
```

## RSA to EC, or EC to RSA

The RSA cert and the EC cert of a domain are two separate certs: the EC
one is kept in the `example.com_ecc` dir. Switching issues a new cert next
to the old one, and both keep renewing. Take the old one off the renewal
list:

```sh
acme.sh --remove -d example.com          # the RSA cert
acme.sh --remove -d example.com --ecc    # the EC cert
```

`--remove` leaves its key and cert files in place.

## You edited the conf file by hand

Revert the edit first. Otherwise `--issue --keylength <new length> --force`
sees the saved length already equal to the new one and keeps the old key.

## ec-256 certs

From version 3.1.8 on, a renewal moves an ec-256 cert to a new ec-384 key
by itself; no `--issue` is needed for that. A cert issued with
`--keylength ec-256 --force` keeps its ec-256 key. With
`--always-force-new-domain-key`, that renewal still uses the ec-256 key
pre-generated last time, and the next renewal gets the ec-384 key.

From version 3.1.9 on, the renewal that replaces the ec-256 key with the
ec-384 key first copies the old key, mode 600, to `backup/key.ec-256.bak`
in the cert dir:

```
~/.acme.sh/example.com_ecc/backup/key.ec-256.bak
```

If the copy cannot be made, the renewal stops before it orders the new
cert, and the cron job tries again. An existing copy is never replaced.
Keys moved by 3.1.8 were not kept.
