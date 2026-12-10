# oidc-discovery-probe

Static OpenID Connect discovery fixture used by security researcher `coretism` for an authorized
DigitalOcean bug-bounty test (Intigriti program). It contains no code and tracks nothing.
The `*_endpoint` / `jwks_uri` values point at the program's designated SSRF canary host only
(`ssrf-sheriff.internal.digitalocean.com`), per the program's SSRF proof-of-impact instructions.
