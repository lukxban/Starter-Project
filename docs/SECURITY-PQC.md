# Post-quantum cryptography (PQC) notes

Documentation-only note from the fleet PQC readiness audit. **No algorithm or crypto implementation changes in this PR.**

## Allowlist

Allowed public-key algorithms for new work in this fleet:

- NIST **P-384**
- **RSA-3072**
- **ML-KEM\***
- **ML-DSA\***

Do **not** hand-roll cryptography. Prefer library and platform config upgrades.

## Audit findings (this repository)

No public-key cryptography findings in the audit pass (status: `brief-no-pk`).

- Flagged non-allowlist PK: **0**
- Allowlisted PK refs in-repo (P-384 / RSA-3072 / ML-KEM / ML-DSA): **0**

Starter/template static HTML project; no first-party TLS, SSH, JWT, or signing crypto was flagged.

Evidence: project store `internal/pqc/repos/lukxban__Starter-Project.md`; fleet report `docs/pqc-readiness-audit.md`.

## Next steps

1. **Hybrid KEX** — Prefer TLS 1.3 hybrid key exchange (**X25519MLKEM768**) on any hosting edge or reverse proxy when the platform supports it; document gaps if not. If SSH deploy appears later, prefer OpenSSH **mlkem768x25519-sha256** (interim stopgaps only: P-384 or RSA-3072).
2. **ML-DSA** — Plan **ML-DSA** (or hybrid) for certificates, artifact signing, and app signatures when CAs/vendors support it.

This file is intentionally short. Migration code changes wait on explicit go-ahead and must not invent crypto.
