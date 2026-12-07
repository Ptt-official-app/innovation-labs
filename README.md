---
slug: 3
title: 3/ZK-TELECOM-PROOF-OF-PERSONHOOD
name: Wallet-Based Identity Verification via Telecom VC for Online Forums
status: raw
category: Standards Track
tags: zero-knowledge, proof-of-personhood, privacy, anonymous-credentials, openac, telecom-verification
editor: Nicole Yeh <nicole@ethereum.org>
contributors:
  - Moven Tsai <moven.tsai@ethereum.org>
  - Nicole Yeh <nicole@ethereum.org>
  - Vivian Jeng <vivian.jeng@ethereum.org>
---

# Change Process

This document is governed by [1/COSS](https://github.com/privacy-ethereum/zkspecs/tree/main/specs/1) (COSS).

# Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

# Abstract

This specification defines an OpenAC-based privacy-preserving proof-of-personhood protocol that lets a user of an online forum (the reference deployment is the PTT forum) obtain a "verified personhood" status for their forum account by presenting a Telecom VC verifiable credential from a wallet, without disclosing any credential attributes to the forum.

It applies the use case of [2/ZK-PROOF-OF-PERSONHOOD](https://github.com/ethereum/zkID/blob/main/specs/2-zk-proof-of-personhood/README.md) to a different credential and deployment model. In 2/ZK-PROOF-OF-PERSONHOOD the prover holds an X.509 citizen certificate and talks to the forum's verifier directly. In this specification the prover holds a Telecom VC in a wallet app, and a three-party flow connects the forum, a verifier service and the wallet.

Personhood eligibility is satisfied by proof of possession of a valid Telecom VC credential under an accepted credential profile. A telecom carrier issues the credential after its subscriber registration process, so the credential attests that a registered human subscriber stands behind it.

The protocol adopts the OpenAC prepare-reblind-show model and includes device binding for each presentation. The verifier returns only a minimal eligibility result (`pass` / `fail`) plus metadata.

This version is **session-scoped**: it does not derive a nullifier. Each verification is unlinkable to every other verification, including verifications for other accounts on the same forum. As a consequence, this version does not cryptographically prevent one person from verifying several forum accounts (see [Sybil Resistance](#sybil-resistance)).

# Motivation

Online forums need to separate human-operated accounts from automated or mass-registered ones in order to reduce spam, vote manipulation and coordinated abuse. Traditional personhood checks (SMS OTP to a phone number, ID-document upload) require the forum to collect and retain personal data such as phone numbers, names or ID images.

Forums such as PTT have historically required a phone number or other personal data at registration, which creates a long-lived store of PII tied to pseudonymous accounts.

This specification defines a primitive that separates *eligibility* (a registered telecom subscriber stands behind this account) from *identity disclosure* (who that subscriber is). The forum learns only that a valid Telecom VC was presented from a device-bound wallet for the current verification session.

# OpenAC Profile

This specification defines an application profile of OpenAC for proof of personhood.

Conforming implementations MUST:

1. separate reusable credential preparation from per-presentation show proof generation,
2. support re-randomization / reblind of prepared state and linked proof material,
3. perform a fresh reblind step for each presentation before generating the presentation proof,
4. include device binding for each presentation, bound to the verifier's fresh session challenge, and
5. allow the verifier to validate consistency between the prepared-state relation and the show relation for the current presentation.

This version does not define:

- credential issuance flows,
- trust-anchor or allowlist management,
- revocation source, list location, or concrete revocation mechanism,
- wallet attestation lifecycle,
- a nullifier or other duplicate-verification mechanism, or
- the underlying proving backend, commitment scheme, or exact public-input encoding.

These remain external to this specification or are to be defined in a future revision.

# Roles

- **Holder**: the forum user, who holds a Telecom VC in a wallet app on their device.
- **Wallet**: the app that stores the Telecom VC and generates proofs (the reference deployment uses the TWDIW Official App).
- **Forum frontend**: the forum client that the user is signed in to (for PTT: Ptt-iOS, Ptt-Android, or a web / terminal client).
- **Forum backend**: the forum's server, which owns the user's account and stores the resulting personhood status (for PTT: the BBS server backend).
- **Verifier**: an OpenAC verifier service that creates verification sessions, serves presentation requests, and verifies proofs. It MAY be operated by the forum or by a third party.

The forum backend and the verifier are distinct roles even when the same operator runs both.

# Specification

## System Requirements

Implementations MUST provide:

### 1. Credential Model

The credential in scope is a Telecom VC verifiable credential.

Implementations MUST support proof of credential validity / holder possession for an accepted Telecom VC credential profile.

The Telecom VC credential profile in scope for this version includes the following authenticated fields:

- `name`
- last 5 digits of the registered phone number
- last 3 digits of the registered phone number

For proof of personhood, eligibility is satisfied by proving possession of a valid Telecom VC credential under an accepted credential profile. Unlike an identity-match flow, the forum does not supply expected values, and the proof MUST NOT disclose, or compare against verifier-supplied values, the `name` or any phone-number digits.

This version does not define the exact Telecom VC credential attribute schema beyond the three fields above. Implementations MUST use a credential profile whose authenticated payload is sufficient to support:

1. credential validity / holder possession, and
2. identification of the credential as an accepted Telecom VC profile for this verification flow.

### 2. Verification Session

The forum backend MUST create a server-side verification session for each personhood verification attempt.

A verification session is initiated on behalf of exactly one signed-in forum account. The forum backend MUST keep the mapping between `session_id` and the forum account on its own side. The forum account identifier MUST NOT be sent to the verifier or to the wallet.

A verification session MUST include:

- `session_id`
- `nonce`
- `request_uri` or an equivalent signed request object
- `expires_at`
- `purpose = proof_of_personhood`

The verifier MUST enforce:

- `nonce` uniqueness,
- single-use session semantics, and
- server-side expiry validation.

### 3. Presentation Request

The wallet MUST fetch the presentation request via `request_uri` or an equivalent request object reference.

The presentation request MUST carry the parameters required for wallet-side validation, including:

- `nonce`
- `aud`
- `purpose`
- `schema_version`
- `expires_at`

This version uses `purpose = proof_of_personhood`.

The presentation request SHOULD also carry a human-readable relying-party display name (e.g., "PTT") so the wallet can show the user which forum is asking.

### 4. Wallet Request Validation

Before proof generation, the wallet MUST validate the presentation request.

The wallet MUST reject requests where any of the following checks fail:

- audience validation (`aud`)
- nonce presence / integrity
- `purpose == proof_of_personhood`
- `expires_at` has not been exceeded
- `schema_version` is supported

### 5. Credential Selection and Local Validation

The wallet MUST select a Telecom VC verifiable credential for this flow.

Before proof generation, the wallet MUST perform local validation checks and fail fast when these checks do not pass.

At minimum, local validation MUST include:

- format / schema sanity
- credential not expired

When revocation status is available, implementations SHOULD check it before proof generation. Revocation checks MUST NOT send any credential identifier to a remote service (see [Revocation / Invalidation](#revocation--invalidation)).

This version requires revocation / invalidation handling, but the revocation source, list location, and concrete implementation mechanism are to be defined.

### 6. OpenAC Preparation and Re-randomization

The wallet MUST support a reusable OpenAC preparation step for the selected credential.

The preparation step MUST validate the credential under the integrated credential-verification profile and derive a prepared state sufficient for later presentation proofs.

Implementations MAY precompute batches of prepared states or batches of re-randomized prepared states for future presentations.

For each presentation, the wallet MUST:

1. select one prepared state associated with the credential, and
2. perform a fresh re-randomization / reblind step before generating the presentation proof.

Implementations MUST NOT treat a previously generated presentation transcript as valid for a later session.

The verifier MUST be able to validate consistency between the current presentation proof and the prepared-state relation used for that presentation.

### 7. Device Binding

Implementations MUST bind each presentation to a device-bound key and to the verifier's fresh session challenge.

Device binding MUST authorize the current presentation for the current session and MUST be checked as part of proof verification.

This version does not fix whether the device-bound key is held in a secure element or another protected key store, but deployments MUST document the device-key protection model they rely on.

### 8. Proof Statement

For `purpose = proof_of_personhood`, the prover MUST generate an OpenAC proof package bound to the active verification session showing that:

1. the prover possesses the selected Telecom VC credential,
2. the credential is valid under the integrated credential-verification profile,
3. the credential satisfies the accepted Telecom VC profile for this verification flow,
4. the presentation is linked to the prepared state and its fresh re-randomized / reblinded representation used for the current session,
5. the presentation is device-bound for the current session, and
6. the proof is bound to the verifier challenge and request context.

Successful verification of items 1-6 satisfies the forum's personhood eligibility requirement.

The proof MUST bind to:

- `nonce`
- `aud`
- `purpose`

### 9. Proof Submission

The wallet MUST submit the proof package to the verifier.

The submission MUST include:

- `session_id`
- a proof package sufficient to validate the prepared-state relation, the current show relation, their linkage, and device binding for the current presentation
- public inputs required for verification of session binding
- metadata required for versioning / proof interpretation

### 10. Forum Result Model

The verifier MUST return only:

- a minimal eligibility decision (`pass` or `fail`), and
- non-PII metadata required for forum operation.

The verifier MUST NOT return raw credential fields or other raw identity data to the forum backend.

A minimal metadata set SHOULD include:

- `verified_at`
- `expires_at`
- `proof_type`
- `schema_version`
- `purpose`

### 11. Personhood Status Scope

A `pass` result applies to the single forum account that initiated the verification session.

The forum backend MAY record a "verified personhood" status (e.g., a badge or an account flag) on that account after a `pass` result. When it does:

- the status MUST be attributed only to the account mapped to `session_id` on the forum backend,
- the forum backend MUST NOT store any credential attributes, proof bytes, or other values that could link the status to the holder's real-world identity,
- the forum backend SHOULD record the status with an expiry (e.g., no later than the credential's validity period, when the wallet discloses it as metadata) and SHOULD let the user re-verify after expiry, and
- the forum backend MUST NOT treat the status as an identity assertion or as evidence that the account is the only account belonging to that person.

## Protocol Flow

Implementations MUST support the following flow:

1. The signed-in user starts personhood verification from the forum frontend (e.g., "Verify you are human" in account settings).
2. The forum frontend asks the forum backend to start verification.
3. The forum backend requests a verification session from the verifier and stores the mapping `session_id → forum account` on its own side.
4. The verifier returns `session_id`, `nonce`, `request_uri` (or equivalent request object), and `expires_at`.
5. The forum frontend shows a QR code (desktop / web / terminal clients) or opens a deep link to the wallet (mobile clients on the same device).
6. The wallet fetches the presentation request via `request_uri`.
7. The wallet validates request fields (`aud`, `nonce`, `purpose`, `schema_version`, `expires_at`) and shows the user which forum is asking.
8. The wallet selects a Telecom VC credential and performs local validation.
9. The wallet retrieves or constructs an OpenAC prepared state for the selected credential. If no prepared state exists, the wallet runs the preparation step. Implementations MAY already have precomputed prepared states offline.
10. The wallet selects one prepared state and performs a fresh re-randomization / reblind step for the current presentation.
11. The device authorizes the current presentation by signing the session challenge / nonce or by producing an equivalent device-bound authorization input.
12. The wallet generates the show proof over the re-randomized state, the request context, and the device-binding witness.
13. The wallet asks for explicit user consent (see [Consent Before Submission](#consent-before-submission)), then submits `proof package + public inputs + session_id` to the verifier.
14. The verifier validates the proof package, the prepared-state relation, the show relation, their linkage, device binding, session binding, and anti-replay conditions.
15. The verifier makes the `pass` / `fail` result and allowed metadata available to the forum backend.
16. The forum backend retrieves the result for `session_id`, and on `pass` records the verified personhood status on the mapped account per [Personhood Status Scope](#11-personhood-status-scope).
17. The forum frontend shows the outcome to the user.

## Circuit Design

This version defines the OpenAC proof pipeline and verification constraints, but does not fix the underlying proving backend, commitment scheme, or credential encoding profile.

### Relation Split

Implementations MUST realize the proof pipeline as two linked relations:

1. a prepare relation for reusable credential preparation, and
2. a show relation for the current presentation.

This mirrors the two-circuit split of 2/ZK-PROOF-OF-PERSONHOOD (a credential circuit and a session-binding circuit linked by a blinded commitment), without fixing the concrete circuits.

### Prepare Relation

The prepare relation is an offline or amortized relation associated with the selected credential.

#### Private Inputs

Private inputs to the prepare relation MUST be sufficient to prove:

- possession of the selected Telecom VC credential,
- credential validity under the integrated credential-verification profile, and
- construction of the prepared state used for later presentations.

#### Public Inputs

This version does not freeze the exact public inputs of the prepare relation.

Implementations MUST expose whatever public verification context is necessary for the verifier to validate the prepared-state relation for the current presentation. These public inputs MUST NOT include any credential attribute or any stable credential identifier.

#### Prepare Relation Operations

The prepare relation MUST enforce that:

1. the selected credential is valid under the integrated credential-verification profile,
2. the authenticated payload is parsed or normalized as required by that profile,
3. the credential is recognized as an accepted Telecom VC profile for this verification flow, and
4. a prepared state is constructed for later linkage to a presentation proof.

### Re-randomization / Reblind Step

From a prepared state, the wallet MUST derive a fresh presentation state for the current presentation.

The re-randomization / reblind step MUST refresh the hidden representation used by the presentation.

The verifier MUST be able to validate consistency between the show relation and the re-randomized prepared state used for that session.

This version does not freeze the exact linkage mechanism.

### Show Relation

The show relation is the online, per-presentation relation.

#### Private Inputs

Private inputs to the show relation MUST be sufficient to prove:

- linkage to the selected prepared state,
- compatibility with the accepted Telecom VC profile required for this verification flow, and
- device-bound authorization for the current session.

#### Public Inputs

Public inputs MUST be sufficient to verify session binding and request compatibility.

At minimum, the verifier MUST be able to validate consistency against:

- `nonce` (or an equivalent nonce-binding public value)
- `aud`
- `purpose`
- `schema_version`
- `expires_at`, when represented as part of the public verification context
- any public linkage material required by the integrated OpenAC profile

This version does not freeze the exact public-input encoding.

#### Show Relation Operations

The show relation MUST enforce the following claims for the active session:

1. **Credential profile compatibility**

   The presentation is linked to a Telecom VC credential profile accepted by the verifier for this verification flow.

   Personhood eligibility is derived from possession of a valid credential in that profile, not from disclosure or comparison of `name` or phone-number digits.

2. **Prepare / show linkage**

   The current presentation is linked to the prepared state associated with the credential and to the fresh re-randomized / reblinded state used in the current session.

3. **Device binding**

   The current presentation is authorized by a device-bound key for the verifier's fresh session challenge or equivalent authorization input.

4. **Session binding**

   The proof is bound to the verifier request context:

   - `nonce`
   - `aud`
   - `purpose = proof_of_personhood`

5. **Request compatibility**

   The proof is generated for a supported `schema_version`.

### Outputs

This version does not define any disclosed outputs from the credential.

The verifier outcome exposed to the forum backend is limited to:

- `pass` / `fail`
- allowed metadata only

## Proof Output Format

Implementations MUST serialize proof submissions in a deterministic format.

A minimal proof submission object SHOULD include:

```text
{
  session_id: <string>,
  proof: <bytes or proof package>,
  public_inputs: <implementation-defined>,
  metadata: {
    schema_version: <string>,
    proof_type: <string>,
    purpose: "proof_of_personhood"
  }
}
```

The `proof` field MUST contain sufficient material to verify the current OpenAC presentation, including the prepared-state relation, the current show relation, their linkage, and device binding.

A minimal verifier result object SHOULD include:

```text
{
  decision: "pass" | "fail",
  metadata: {
    verified_at: <timestamp>,
    expires_at: <timestamp>,
    proof_type: <string>,
    schema_version: <string>,
    purpose: "proof_of_personhood"
  }
}
```

## Verifier API

This section specifies the network interface that conforming verifiers SHOULD expose so that forum backends, wallets, and SDKs can integrate against a stable contract independent of any specific verifier implementation.

The Verifier API does not modify the cryptographic protocol or circuit relations defined in [Specification](#specification). It defines the wire-level operations needed to create sessions, deliver presentation requests to the wallet, accept proof submissions, expose session results, and report errors.

This section describes the 3-party deployment topology used by this specification (forum backend ↔ verifier ↔ wallet), where the forum backend and the wallet interact with the verifier through distinct operations rather than a single prover-verifier channel. This differs from the 2-party topology (relying party == verifier) used in [2/ZK-PROOF-OF-PERSONHOOD](https://github.com/ethereum/zkID/blob/main/specs/2-zk-proof-of-personhood/README.md); where applicable, the `nonce` used here corresponds to the `challenge` term used in that specification's Verifier API, and both serve the same anti-replay role.

This specification does not use a nullifier. 2/ZK-PROOF-OF-PERSONHOOD uses a nullifier to enforce a permanent one-time verification per credential and `app_id`. This specification instead scopes each `pass` to the single forum account that initiated the session (see [Personhood Status Scope](#11-personhood-status-scope)) and relies on fresh re-randomization for unlinkability across sessions (see [Unlinkability and Re-randomization](#unlinkability-and-re-randomization)). A persistent nullifier would let the forum link every verification made with the same credential, which this version is designed to avoid. A future revision MAY introduce a nullifier to enforce one verified account per credential per forum (see [Sybil Resistance](#sybil-resistance)); such a revision MUST document the resulting trade-off against unlinkability.

### Operations

Conforming verifiers MUST support the semantic operations listed below. RECOMMENDED URL paths are provided for HTTP/JSON deployments; gRPC and other transports MAY use equivalent method names.

#### Session Creation

The verifier MUST expose a session creation operation, consumed by the forum backend.

- RECOMMENDED HTTP endpoint: `POST /session`
- Request body MUST include `purpose` (`proof_of_personhood`) and `aud`, and SHOULD include `schema_version` and any relying-party context required by the deployment (e.g., a forum identifier when a verifier serves multiple forums). The request body MUST NOT include the forum account identifier.
- Response body MUST include:
  - `session_id`: a unique identifier for this verification session
  - `nonce`: a fresh, unpredictable value bound into the presentation request and later the proof
  - `request_uri`: a reference the wallet uses to retrieve the presentation request, or an equivalent signed request object
  - `expires_at`: timestamp after which the session MUST be rejected
- Issued sessions MUST satisfy the freshness and single-use requirements in [Verification Session](#2-verification-session).

#### Presentation Request Retrieval

The verifier MUST expose a presentation request retrieval operation, consumed by the wallet via `request_uri`.

- RECOMMENDED HTTP endpoint: `GET` the opaque `request_uri` returned by Session Creation.
- Response body MUST include the fields required by [Presentation Request](#3-presentation-request): `nonce`, `aud`, `purpose`, `schema_version`, `expires_at`.

#### Proof Submission

The verifier MUST expose a proof submission operation, consumed by the wallet.

- RECOMMENDED HTTP endpoint: `POST /verify`
- Request body: the proof submission object specified in [Proof Output Format](#proof-output-format).
- Response body MUST include:
  - `decision`: one of `"pass"` or `"fail"`
  - `error_code`: present when `decision == "fail"`; one of the canonical values listed under [Error Codes](#error-codes)
  - `error_message`: human-readable supplementary message; SHOULD NOT contain raw proof bytes or other sensitive material
- Response body MAY include `verified_at` and additional non-PII metadata required for relying-party operation.
- The verifier MUST perform every validation step required by [Proof Verification](#proof-verification) before returning `pass`.
- The verifier MUST record `session_id` as consumed per the single-use semantics of [Verification Session](#2-verification-session) before returning `pass`. Recording MUST be an atomic check-and-set, so that concurrent submissions for the same `session_id` cannot both return `pass`.

#### Session Result Retrieval

Because the forum backend is not a party to the wallet's proof submission call, the verifier MUST expose a way for the forum backend to retrieve the outcome of a session it created.

- RECOMMENDED HTTP endpoint: `GET /session/{session_id}/result`
- Response body MUST include a `status` of `"pending"`, `"pass"`, or `"fail"`, and, once resolved, the same `decision` and metadata fields returned by Proof Submission.
- Only the forum backend that created the session SHOULD be able to retrieve its result.
- Verifiers MAY additionally support a webhook callback, registered at Session Creation, in place of or alongside polling.

#### Status Queries

Verifiers SHOULD expose a read-only status endpoint so that wallets can confirm a credential profile is still accepted before proof generation:

- Accepted credential profile status: RECOMMENDED `GET /credential-profile/status`. Response MUST include an enumeration of the Telecom VC profile identifiers currently accepted by this verifier (matching [Credential Model](#1-credential-model)).

### Error Codes

When `decision == "fail"`, verifiers MUST set `error_code` to one of the following canonical values:

| Code | Meaning |
| --- | --- |
| `INVALID_PROOF` | The proof package failed cryptographic verification. |
| `INVALID_SESSION` | The submitted `session_id` does not match a session created by this verifier. |
| `EXPIRED_SESSION` | The submitted `session_id` was issued by this verifier but has expired. |
| `SESSION_ALREADY_USED` | The submitted `session_id` has already been consumed by a prior proof submission. |
| `INVALID_AUD` | The submitted `aud` does not match the expected audience for this session. |
| `INVALID_PURPOSE` | The submitted `purpose` is not `proof_of_personhood`. |
| `UNSUPPORTED_SCHEMA_VERSION` | The submitted `schema_version` is not supported by this verifier. |
| `PREPARE_SHOW_LINKAGE_MISMATCH` | The show relation does not validate against the prepared-state relation for this presentation. |
| `DEVICE_BINDING_INVALID` | Device-binding authorization did not validate for the current session. |
| `MALFORMED_REQUEST` | The submission body could not be parsed against the expected schema. |
| `INTERNAL_ERROR` | The verifier encountered an internal failure unrelated to proof contents. |

Additional implementation-defined error codes MAY be returned but MUST NOT collide with the canonical names above.

### Authentication

This version does not specify a verifier-to-forum-backend or verifier-to-wallet authentication mechanism. Deployments MUST document the authentication model they rely on (e.g., mutual TLS, bearer tokens, IP allowlist, none). A future revision MAY standardize this.

### Transport

- HTTP/JSON over TLS is RECOMMENDED for general integration. Request and response bodies MUST be valid UTF-8 JSON conforming to the schemas defined above.
- gRPC over TLS is OPTIONAL and provides equivalent semantic operations. When gRPC is offered, method names SHOULD parallel the HTTP endpoint names (e.g., `CreateSession`, `Verify`, `SessionResult`, `CredentialProfileStatus`).
- Other transports (e.g., WebSocket, message queue) MAY be implemented provided the semantic operations and error contract above are preserved.

## Proof Verification

### Verifier MUST

- validate the proof package and linked proof artifacts against the provided public inputs,
- validate the prepared-state relation and the show relation for the current presentation,
- validate prepare / show linkage for the current presentation,
- validate device binding for the verifier's fresh session challenge or equivalent authorization input,
- validate that `session_id` identifies an active verification session,
- validate that submitted public inputs match the active session context,
- validate `purpose == proof_of_personhood`,
- reject expired sessions / requests,
- enforce single-use semantics for the session / nonce,
- reject replayed submissions, and
- return only `pass` / `fail` plus allowed metadata to the forum backend.

### Verifier SHOULD

- ensure the forum-facing result contains no raw credential fields,
- maintain operational logging that is sufficient for debugging without storing raw identity data or proof bytes, and
- document the deployment's device-key protection model and accepted Telecom VC profile assumptions.

## Error Handling

Implementations MUST handle:

- request fetch failure,
- invalid request parameters,
- unsupported `schema_version`,
- malformed credential,
- expired credential,
- missing or invalid prepared state,
- re-randomization / reblind failure,
- missing or invalid device-binding authorization,
- proof generation failure,
- invalid proof package,
- invalid or expired session,
- session mismatch between submission and active verifier context, and
- replayed proof / replayed session.

Error responses MUST include:

- error code (set per the canonical taxonomy in [Error Codes](#error-codes)),
- error message, and
- error details, when available.

## Interoperability Constraints

- Implementations MUST use the same request semantics for `purpose`, `aud`, `nonce`, `schema_version`, and `expires_at`.
- Implementations MUST treat `purpose = proof_of_personhood` consistently across wallet, verifier, and forum integration surfaces.
- Implementations MUST consistently interpret the accepted Telecom VC profile used to satisfy personhood eligibility for this flow.
- Implementations MUST consistently interpret the device-binding requirements of the integrated OpenAC profile.
- Implementations MUST ensure the forum backend receives only `pass` / `fail` plus allowed metadata.
- Implementations MUST scope a successful verification to the single forum account that initiated the session.
- Request retrieval and proof submission MUST use HTTPS / TLS.

# Security Considerations

## Privacy and Data Minimization

The forum MUST receive no raw identity data from the credential.

The forum result is limited to:

- eligibility decision, and
- allowed metadata required for operational handling.

The verifier MUST NOT learn which forum account a session belongs to. The forum backend alone holds the `session_id → account` mapping.

When the forum operator also operates the verifier, the operator MUST keep verifier logs separate from account data and SHOULD NOT retain proof bytes or public inputs after the session result is resolved.

## Unlinkability and Re-randomization

Per-presentation unlinkability depends on fresh re-randomization / reblind of prepared state and linked proof material before each presentation.

Wallets MUST NOT reuse presentation artifacts across sessions.

If re-randomization is omitted, reused, or incorrectly implemented, the forum or colluding verifiers MAY be able to link presentations, and therefore forum accounts, that should otherwise be unlinkable.

## Sybil Resistance

Because this version does not derive a nullifier, a single holder can complete verification for several forum accounts, one session at a time. The forum cannot detect this from the proof.

This version therefore provides:

- **Raised cost of automation**: every verified account requires a valid, device-bound Telecom VC presentation, which a script cannot produce at scale without access to carrier-registered subscribers and their devices.
- **No one-person-one-account guarantee**: the forum MUST NOT rely on the verified personhood status to enforce one account per person (e.g., for one-person-one-vote polls).

Forums that need one-person-one-account semantics SHOULD use [2/ZK-PROOF-OF-PERSONHOOD](https://github.com/ethereum/zkID/blob/main/specs/2-zk-proof-of-personhood/README.md) or a future revision of this specification that adds a per-forum nullifier. Forums MAY apply non-cryptographic rate limits (e.g., a maximum number of verifications per forum per time window) as a partial mitigation, provided these do not reintroduce credential linkability.

## Device Binding and Transfer Resistance

Device binding reduces credential sharing risk by binding the current presentation to a device-bound key and the verifier's fresh session challenge.

The strength of this protection depends on the protection model of the device-bound key.

If the device-bound key can be exported, duplicated, or replayed outside the intended device context, non-transferability is weakened.

Device binding does not prevent a holder from voluntarily verifying another person's forum account by scanning that account's QR code. This is a form of the sharing described in [Sybil Resistance](#sybil-resistance).

## Anti-Replay

Replay resistance depends on the combination of:

- unique `session_id`,
- unique `nonce`,
- session expiry, and
- verifier-side single-use enforcement.

A verifier MUST reject:

- reused proofs for the same session,
- reused session / nonce submissions, and
- expired verification requests.

## Session Hijacking

Because the QR code or deep link carries the session's `request_uri`, an attacker who obtains another user's `request_uri` could complete the verification on their own device and grant personhood status to the victim's account, or the reverse. Forum frontends SHOULD show the QR code only to the signed-in user, SHOULD keep `expires_at` short, and SHOULD NOT include `request_uri` in URLs that may be logged or shared.

## Proof Integrity

Verifier implementations MUST reject:

- modified proofs,
- proofs whose public inputs do not match the active session,
- proofs generated for the wrong `purpose`, and
- presentations missing valid device binding.

## Revocation / Invalidation

Current planning requires local credential validation and notes revocation-status checks when available.

This version requires revocation / invalidation support, but does not yet standardize the revocation source, list location, implementation mechanism, or representation inside the proof. These items are to be defined.

When a mechanism is defined, it SHOULD follow the privacy model of 2/ZK-PROOF-OF-PERSONHOOD: the holder generates any non-revocation witness locally (e.g., from a downloaded Sparse Merkle Tree snapshot) and never sends a credential identifier to a remote service.

## External Trust and Issuance Assumptions

Personhood eligibility depends on a deployment assumption: the accepted Telecom VC profile is issued by a trusted telecom carrier whose subscriber registration process reliably binds each credential to a real, registered subscriber.

Trust-anchor selection, issuer allowlisting, and validation of carrier-specific issuance policy are external to this specification and MUST be documented by deployments.

## Known Scope Limits

- Telecom VC is the only credential in scope.
- No credential attributes (`name` or phone-number digits) are disclosed or compared in this flow.
- This version does not derive a nullifier and does not enforce one verified account per person (see [Sybil Resistance](#sybil-resistance)).
- The exact Telecom VC attribute schema beyond `name`, the last 5 digits of the phone number, and the last 3 digits of the phone number is not defined in this version.
- The exact proving backend, commitment scheme, and public-input encoding are not fixed in this version.
- The revocation source, list location, and concrete revocation mechanism are to be defined.
- On-chain verification is out of scope; see the On-Chain Verification Status section of 2/ZK-PROOF-OF-PERSONHOOD for the reasons it is deferred for OpenAC proofs.

# Implementation Notes

This specification is intended for:

- integration with a wallet / proof-generation UI,
- a standalone verifier service or SDK-like integration kit, and
- forum flows where account personhood status is determined by a privacy-preserving verification result.

The current implementation track includes:

- wallet integration in the TWDIW Official App,
- forum integration in the PTT ecosystem: entry points in [Ptt-iOS](https://github.com/Ptt-official-app/Ptt-iOS) and [Ptt-Android](https://github.com/Ptt-official-app/Ptt-Android) (deep link to the wallet) and in web / terminal clients (QR code), with session creation and status recording in the BBS server backend,
- verifier-side session creation that returns `session_id`, `nonce`, `request_uri`, and `expires_at`,
- wallet-side request validation for `aud`, `purpose`, `expires_at`, and `schema_version`,
- wallet-side proof generation interfaces that accept challenge / audience / purpose inputs and return proof material, public inputs, and metadata, and
- verifier-side proof submission endpoints that accept `proof`, `public_inputs`, and `session_id`, and return a decision plus metadata.

Specific toolchains such as mobile native bindings, WASM verifier bindings, `mopro-ffi`, or NPM packaging are implementation choices and are not conformance requirements unless a future revision states otherwise.

## User Experience Guidelines

The verification flow involves sensitive credential operations across two apps (the forum client and the wallet). Implementations SHOULD follow these guidelines so users can make informed decisions about their data.

### Privacy Communication

The forum frontend and the wallet MUST clearly communicate:

1. **What the user is verifying.** The user is using a Telecom VC to show the forum that a registered phone subscriber stands behind this account, in exchange for a verified personhood status.
2. **What stays on the device.** The credential, including the name and phone-number digits, never leaves the wallet.
3. **What the forum learns.** Only that verification passed or failed, plus a timestamp. The forum does not learn the user's name or phone number.
4. **What the verifier learns.** A proof that a valid Telecom VC was presented for this session. The verifier does not learn which forum account the session belongs to.

### Consent Before Submission

The wallet MUST include an explicit consent step after proof generation and before submission to the verifier. This step MUST:

- show the requesting forum's display name,
- confirm that verification data has been prepared locally and has not yet been sent,
- summarize what will and will not be sent, and
- require an explicit user action (e.g., button tap) to proceed with submission.

### Technical Detail Separation

Raw cryptographic values, proof-system internals, backend identifiers, and protocol-level field names SHOULD NOT appear in the main UI by default. They SHOULD be available in a collapsed "technical details" section for debugging and support.

### Error Handling UX

Error states MUST:

- display a user-readable title and plain-language explanation,
- recommend a specific next action (retry, restart, or contact support),
- include an error code for support reference, and
- NOT expose credential attributes or private key material in error output.

# References

- [1/COSS](https://github.com/privacy-ethereum/zkspecs/tree/main/specs/1)
- [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt)
- [1/OPENAC](https://github.com/ethereum/zkID/blob/main/specs/1-openac/README.md)
- [OpenAC: Open Design for Transparent and Lightweight Anonymous Credentials](https://github.com/privacy-ethereum/zkID)
- [2/ZK-PROOF-OF-PERSONHOOD](https://github.com/ethereum/zkID/blob/main/specs/2-zk-proof-of-personhood/README.md)
- [TWDIW-integration](https://github.com/zkmopro/TWDIW-integration)
- [TWDIW Official App](https://github.com/moda-gov-tw/TWDIW-official-app)
- [Ptt-iOS](https://github.com/Ptt-official-app/Ptt-iOS)
- [Ptt-Android](https://github.com/Ptt-official-app/Ptt-Android)

# Glossary

**Accepted Telecom VC profile**
A Telecom VC credential profile that the verifier accepts for this verification flow. Possession of a valid credential in this profile is sufficient to satisfy the forum's personhood eligibility policy.

**Device binding**
A proof component that binds the current presentation to a device-bound key and to the verifier's fresh session challenge.

**Prepare relation**
The reusable OpenAC relation that validates the credential under the integrated credential-verification profile and derives a prepared state for later presentations.

**Re-randomization / reblind**
The per-presentation refresh step that changes the hidden representation of the prepared state before the show proof is generated.

**Show relation**
The OpenAC relation executed for the current presentation, proving the current policy, session binding, prepare / show linkage, and device binding.

**Presentation request**
The verifier-generated request that the wallet retrieves through `request_uri` or an equivalent request object and validates before proof generation.

**Verification session**
The server-side state created for a single personhood verification attempt on behalf of one forum account, including `session_id`, `nonce`, `purpose`, and expiry.

**Verified personhood status**
A flag or badge the forum backend records on a forum account after a `pass` result. It asserts that a valid Telecom VC was presented for that account's verification session, not who the holder is and not that the account is the holder's only account.

# Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
