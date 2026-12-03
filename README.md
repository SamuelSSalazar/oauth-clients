# oauth-clients

Static host (GitHub Pages) for Client ID Metadata Documents (CIMD) and their public JWKS, used to
test Auth0 CIMD clients.

Base URL: `https://samuelssalazar.github.io/oauth-clients`

Everything here is **public by design**: CIMD documents and public keys only. Never commit private
keys, client secrets or tokens.

## Layout

```
cimd/       client documents (*.json) and their public JWKS
.nojekyll   serve files as-is, without Jekyll processing
```

A CIMD document's `client_id` is its own URL, so each document must be served at exactly the URL it
names. Moving or renaming a file changes the client's identity.

## Clients

| Document                 | Client type                 |
| ------------------------ | --------------------------- |
| `cimd/public.json`       | Public client               |
| `cimd/confidential.json` | `private_key_jwt` client    |
| `cimd/poppy-agent.json`  | Poppy Personal Agent client |
