# Post-Quantum Cryptography Migration Plan

Status: draft, pending Phase 0 inventory · Last updated: 2026-12-23 · Owner: security lead (role)

## Algorithm classification used by this plan

- **Quantum-vulnerable:** RSA, DSA, DH, ECDH, ECDSA, EdDSA (Ed25519/Ed448), and X25519/X448 when used alone for key exchange or signatures.
- **Fine for now:** AES-256, SHA-256/384/512, SHA-3, HMAC, ML-KEM, ML-DSA, SLH-DSA, LMS/XMSS, and hybrid X25519MLKEM768.
- **Weak today, so fix first:** MD5, SHA-1 signatures, RSA under 2048 bits, DES/3DES, RC4, ECB mode, static IVs, and TLS below 1.2.

## Standing rules

1. Never print, copy, or move private key material. Inventories and tickets name the file only.
2. Keep classical fallbacks while any client still needs them; hybrid (classical + post-quantum) ships before pure post-quantum.
3. Never weaken, skip, or delete a test to make a phase pass.
4. This plan does not switch JWT/JOSE token signing, code signing, or keys held in an HSM or cloud KMS; each is listed under "Needs human design" with its file.
5. Anything not verified against this repository is marked **guess**.

## Starting point

Four files have been reviewed so far: `docs/assets/js/catalog-search.js`, `docs/assets/js/publisher.js`, `docs/publisher-config.json`, and `.github/ISSUE_TEMPLATE/config.yml`. None contains first-party cryptography or key material. `docs/publisher-config.json` holds only a public AdSense client id, with `enabled: false`, empty slots, and `consentIntegration: "not_configured"`, so every gate in `docs/assets/js/publisher.js` stays shut and no ad script is ever requested. Both JS files consume TLS (the catalog-index fetch and the would-be AdSense script load) but configure no crypto themselves. **Guess:** this repository is a static documentation site with no application backend, so most cryptographic decisions live in hosting, CI, and developer workstations rather than in repo files. Phase 0 replaces every guess below with verified entries.

## Phase 0 — Inventory

**Files:** creates `docs/crypto/INVENTORY.md` (new). Already reviewed, no crypto found: `docs/assets/js/catalog-search.js`, `docs/assets/js/publisher.js`, `docs/publisher-config.json`, `.github/ISSUE_TEMPLATE/config.yml`. **Guess:** the CI pipeline lives in `.github/workflows/` — `.github/` exists (issue templates are present), so confirm the workflows.

**Owner (role):** security lead, supported by the docs site owner.

**Tasks:** run the commands below from the repo root; record every hit with file and line in `docs/crypto/INVENTORY.md`; for key material record the file path only — never open, print, copy, or move it.

**Done when (test):** `docs/crypto/INVENTORY.md` exists, and re-running the same commands produces no hit that is missing from the inventory.

**External dependencies:** none.

Inventory commands:

    grep -rIniE "md5|sha-?1|rc4|3des|\bdes\b|ecb|rsa|dsa|ecdh|ecdsa|ed25519|x25519|\bdh\b" --exclude-dir=.git --exclude-dir=node_modules .
    find . -not -path "./.git/*" \( -name "*.key" -o -name "*.pem" -o -name "*.p12" -o -name "*.pfx" -o -name "*.jks" \)
    find . -not -path "./.git/*" \( -iname "*tls*" -o -iname "*ssl*" -o -iname "ssh*_config*" -o -iname "*vpn*" \)

## Phase 1 — Weak-crypto removal (fix first)

**Files:** none known today; the concrete list comes from the Phase 0 inventory. **Guess:** a static docs site contains none.

**Owner (role):** docs site owner for site files; platform engineer for CI.

**Tasks:** remove MD5, SHA-1 signatures, RSA under 2048 bits, DES/3DES, RC4, ECB mode, and static IVs; require TLS 1.2 or higher everywhere the repository controls.

**Done when (test):** the Phase 0 grep returns zero weak-crypto hits, and a TLS scan of the live site (testssl.sh or equivalent) reports no TLS below 1.2 and no weak ciphers.

**External dependencies:** if TLS terminates at the hosting provider, the minimum TLS version is provider-controlled.

## Phase 2 — Hybrid key exchange (TLS, SSH, VPN)

**Files:** no repository file is known to need edits. TLS terminates at the site host; SSH and VPN configuration lives on developer machines and gateways, not in the repo (**guess** — confirm in Phase 0). The two reviewed JS files need no changes; they inherit transport security from the site's TLS, and the AdSense script that `docs/assets/js/publisher.js` would load is disabled by `docs/publisher-config.json` and would in any case be served over Google's own TLS.

**Owner (role):** platform engineer for TLS and VPN; every developer for their own SSH.

**Tasks:** enable X25519MLKEM768 with an X25519 fallback for TLS; move SSH to OpenSSH 9.9+ with its ML-KEM hybrid KEX (`mlkem768x25519-sha256`), or `sntrup761x25519-sha512@openssh.com` on 8.5–9.8, keeping classical fallback; for VPN there is no standards-track post-quantum KEX yet — track WireGuard and IKEv2 vendor roadmaps rather than inventing one.

**Done when (test):** `openssl s_client -groups X25519MLKEM768` completes a handshake with the live site; `ssh -G <host>` lists a hybrid KEX first; every VPN gateway either runs a hybrid or is recorded as blocked.

**External dependencies:** hosting-provider support for hybrid TLS groups; OpenSSL 3.5+ on the TLS terminator; OpenSSH 9.9+ on developer machines; VPN vendor post-quantum roadmaps.

## Phase 3 — Signatures (code signing, JWT, certificates)

**Files:** none known. JWT/JOSE signing, code signing, and HSM/cloud-KMS keys are out of bounds for algorithm changes here — see "Needs human design".

**Owner (role):** security lead; release engineer for signing.

**Tasks:** keep site certificates classical (ECDSA or RSA at 2048 bits or more) until public CAs issue post-quantum certificates and browsers verify them; internal signatures may move to ML-DSA, SLH-DSA, LMS, or XMSS only with human-design sign-off.

**Done when (test):** the inventory shows no SHA-1 or RSA-under-2048 signatures anywhere, and every "Needs human design" item has an open ticket naming its file.

**External dependencies:** public-CA issuance of post-quantum certificates; browser and OS support for verifying them.

## Phase 4 — Pure post-quantum where safe

**Files:** none known; reachable only after Phases 1–3.

**Owner (role):** security lead with the platform engineer.

**Tasks:** remove classical fallbacks one surface at a time, only where client telemetry proves no classical-only client remains; keep fallbacks everywhere else (standing rule 2).

**Done when (test):** for each surface whose fallback was removed, monitoring shows zero failed handshakes from classical-only clients across a full release cycle, and no test was weakened, skipped, or deleted to get there.

**External dependencies:** the population of clients that still needs classical fallbacks.

## Needs human design (this plan does not switch these)

| Item | File | Why a human must design it |
|---|---|---|
| JWT/JOSE token signing | none found yet; Phase 0 to confirm | switching algorithms breaks token verification and needs a rotation design |
| Code signing | none found yet; Phase 0 to confirm | needs signing-infrastructure and key-ceremony design |
| HSM / cloud KMS keys | none found yet; Phase 0 to confirm | needs the KMS operator; key material must never be exported |

## External dependency tracker

| Dependency | Blocks | Owner (role) |
|---|---|---|
| Hosting provider: hybrid TLS groups and minimum TLS version | Phases 1–2 | platform engineer |
| OpenSSL 3.5+ on the TLS terminator | Phases 2, 4 | platform engineer |
| OpenSSH 9.9+ on developer machines | Phase 2 | IT support |
| Public CA post-quantum certificates | Phase 3 | security lead |
| VPN vendor post-quantum roadmap | Phase 2 | platform engineer |
