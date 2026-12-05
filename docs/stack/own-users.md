---
id: own-users
title: Your users live in your own system
sidebar_label: Your own users
description: Register your own signing key with a SnoutData project, sign user tokens in your backend with the claims you choose, and Realtime runs your policies as that user, reading those claims.
---

# Your users live in your own system

Your people sign in to your own app, not to the project. Realtime's private channels and table
changes still need to know who is asking, because they run your policies as the token's user. So
you register the public half of a key your backend signs with, your backend gives each user a
short-lived token carrying the claims you choose, and Realtime accepts it beside the project's own
tokens. Your policies read those claims with `snout_identity.claims()`.

Nothing private leaves your backend: the project only ever holds your public key.

## 1. Make a key and register it

Any of RS256 (RSA, 2048 bits or more), ES256 (EC P-256) or EdDSA (Ed25519). An Ed25519 key with
openssl:

```bash
openssl genpkey -algorithm ed25519 -out signing-key.pem          # private: stays in your backend
openssl pkey -in signing-key.pem -pubout -out signing-key.pub.pem  # public: goes to the project
```

Register the public key, naming it so your tokens can say which key signed them:

```bash
snoutdata keys signing set --pem-file signing-key.pub.pem --kid staff-1 --issuer https://bamboo.example
```

If you already publish a JWKS (most identity providers do), register its URL instead and rotate
keys there whenever you like:

```bash
snoutdata keys signing set --jwks-url https://bamboo.example/.well-known/jwks.json --issuer https://bamboo.example
```

`--jwks-file` takes a JWKS you keep in a file. `--issuer` and `--audience` are optional: when set,
a token must carry that `iss`, and that `aud` (or a list holding it). `snoutdata keys signing`
shows what is set, `snoutdata keys signing clear` removes it, and `set` replaces it. Changing them
needs write access to the project's database. Realtime uses them within about a minute.

A JWKS URL is fetched by Realtime over HTTPS and kept for ten minutes. A token naming a key it does
not hold yet makes it look again, so a new key works as soon as it is published.

## 2. Sign a token for each user

A token signed with your key needs:

| Claim | |
| --- | --- |
| `sub` | Your user's id |
| `role` | `snout_member` for a signed-in person, or `snout_app`. Any other role is refused |
| `exp` | When it stops working, in seconds since 1970. Required; keep it short, an hour or less |
| `iss`, `aud` | When you registered an issuer or an audience |
| anything else | Yours: a country, a team, a list of queues. Your policies read them |

In Node, with nothing installed:

```js
import { createPrivateKey, sign } from 'node:crypto'
import { readFileSync } from 'node:fs'

const key = createPrivateKey(readFileSync('signing-key.pem'))
const part = (value) => Buffer.from(JSON.stringify(value)).toString('base64url')

export function userToken(user) {
  const head = part({ alg: 'EdDSA', typ: 'JWT', kid: 'staff-1' })
  const body = part({
    sub: user.id,
    role: 'snout_member',
    iss: 'https://bamboo.example',
    exp: Math.floor(Date.now() / 1000) + 3600,
    country: user.country
  })
  const signature = sign(null, Buffer.from(`${head}.${body}`), key).toString('base64url')
  return `${head}.${body}.${signature}`
}
```

Any JWT library does the same (`jose` in JavaScript, `PyJWT` in Python). Your backend hands the
token to the signed-in user through your own API, as it hands them anything else.

## 3. Read the claims in a policy

A private channel per country, joined only by staff of that country:

```sql
create policy "staff read their country" on snout_live.signals
  for select to snout_member
  using (snout_live.topic() = 'chats:' || (snout_identity.claims() ->> 'country'));
```

Table changes, the same way, on your own table:

```sql
alter publication snoutdata_realtime add table public.conversations;

create policy "staff see their country's conversations" on public.conversations
  for select to snout_member
  using (country = snout_identity.claims() ->> 'country');
```

`snout_identity.claims() ->> 'sub'` is your user's id as you wrote it. `snout_identity.user_id()`
reads the same claim as a UUID, so use it only when your ids are UUIDs.

## 4. Join with the token

Give the client a function that returns a fresh token; it asks for one at every join:

```js
import { snout } from '@snoutdata/client'

const db = snout('https://<ref>.api.snoutdata.com', '<your app key>', {
  realtime: { accessToken: () => fetch('/api/realtime-token').then((r) => r.text()) }
})

db.live
  .topic('chats:BR', { config: { private: true } })
  .listen('changes', { event: 'INSERT', schema: 'public', table: 'conversations' }, ({ new: row }) => show(row))
  .join()
```

Realtime checks the token again while the channel is open, and closes it when the token expires.
Before that, hand the open channels a new one:

```js
setInterval(async () => db.live.setAuth(await fetch('/api/realtime-token').then((r) => r.text())), 30 * 60 * 1000)
```

A token that is refused says why in the channel's error: an expired token, a key the project does
not know, an issuer or audience it does not accept, or a role other than `snout_member` and
`snout_app`.

## 5. The data API and storage

The same token works with the data API and storage while Realtime is on for the project. Send it as
the bearer beside your app key, and requests run as its user with your claims, so the same policies
apply:

```bash
curl https://<ref>.api.snoutdata.com/rest/v1/conversations \
  -H "apikey: <your app key>" -H "Authorization: Bearer $TOKEN"
```
