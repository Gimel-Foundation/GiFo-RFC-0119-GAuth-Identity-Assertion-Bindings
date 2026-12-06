==================================================
GiFo-RFC 0119 — GAuth Identity Assertion Bindings
==================================================

:Organization: Gimel Foundation gGmbH i.G.
:Authors: G. Wehberg, P. Baran and the Architecture Working Group of Gimel Foundation
:GiFo-Request for Comments: 0119
:Obsoletes: 0.6 (27 May 2026)
:Category: Standards Track
:Date: 06 December 2026
:Version: 0.7 (Working Draft – Under Vendor Review)


Abstract
========

This RFC normatively defines the field-level projection from upstream identity
assertions - SAML 2.0 Assertion, OIDC ID Token, W3C Verifiable Presentation /
Verifiable Credential (including the EUDI-Wallet ARF v1.4 / v1.5 sub-profile and
the SD-JWT VC + Key-Binding JWT presentation form) - onto the GAuth synthetic
identity-assertion envelope consumed by Gimel Foundation services downstream.
The envelope shape itself is defined in RFC 0210 §6.1.1. This RFC specifies, per
protocol family, which upstream fields populate which envelope fields, which
fields gate Resource-AS acceptance without being propagated, how lifetime and
freshness are truncated, how holder-of-key binding is canonicalized and
discriminated across protocol families, how replay is detected, and how the
EUDI-Wallet ARF compliance points cascade into the projection.

Three structural design principles do load-bearing work throughout:

(i)   subject is always re-resolved against the local directory, never copied
      from the upstream assertion, so NameID / sub / actor_object_id forgery
      does not propagate;
(ii)  the §4 / §5 / §6 binding tables are mirror-symmetric across protocol
      families, so a downstream consumer cannot infer the upstream protocol
      from envelope shape alone;
(iii) the ``principal_evidence.holder_of_key_thumbprint`` field is
      envelope-shape-symmetric but not value-equivalent across protocol
      families even when the underlying key material is identical, because
      §5.7a mTLS hashes the certificate as presented in the TLS handshake
      while §4.7.3 X.509 hashes the certificate carried in SAML
      ``<KeyInfo>`` and the two routinely differ under cross-signing,
      mid-validity re-issuance, or chain re-composition - cross-family
      comparisons MUST discriminate via
      ``principal_evidence.holder_of_key_binding_type``.

This RFC is normative for the field-projection layer above XAA
(``draft-ietf-oauth-identity-assertion-authz-grant``) — bridges implementing
XAA at the wire still need §4 / §5 for envelope synthesis. Out of scope:
WS-Federation (explicit-exclude target per OI-2), Shibboleth-extensions to
SAML-Core, CAS, ledger-anchored DIDs, mDoc-internal CBOR (in-scope target for
v0.6 per OI-9), and PQC novel-primitive binding constructs (in-scope path for
standard-algorithm PQC migration via §2.4 + §6.9 (e); novel-primitive
constructs deferred to a successor RFC).

::

    Gimel Foundation gGmbH i.G., www.GimelFoundation.com, Operated by Gimel Technologies GmbH:
    MD: Bjørn Baunbæk, Dr. Götz G. Wehberg – Chairman of the Board: Daniel Hartert
    Hardtweg 31, D-53639 Königswinter, Siegburg HRB 18660, www.Gimel.io

Status of This Memo — Working Draft
===================================

This document is published as a working draft, Standards Track.

The document is open to community review and to vendor feedback.

Legal Notice
============

Copyright (c) 2026 Gimel Foundation and the persons identified as the document
authors. All rights are reserved.

This document is subject to GiFo-RFC 0080 (Legal Provisions Relating to GiFo
Documents), GiFo-RFC 0090 (Rights in Contributions), and GiFo-RFC 0100
(Intellectual Property Rights Policy) in effect on the date of publication of
this document.

This specification is published under the Apache License 2.0, consistent with
GiFo-RFCs 0110, 0111, 0115, 0116, 0117, 0118, 0125, 0130, 0140, 0150, 0160,
0170, 0180, 0210 and 0420. For this RFC, any AI enabled Governance support,
Web3 integration as well as DNA-based identity and PQC associated is excluded.
Such Exclusions apply in line with Gimel Foundation\`s Legal Terms GiFo-RFC
0080 - 0100. Patents are pending.

Trademark Notice. Product names, trademarks, and registered trademarks
referenced in this document are the property of their respective owners and are
used here for descriptive identification purposes only under nominative fair
use principles. No endorsement, sponsorship, partnership, or affiliation is
implied.

Notational Conventions
======================

The key words **Must**, **Must Not**, **Required**, **Shall**, **Shall Not**,
**Should**, **Should Not**, **Recommended**, **May**, and **Optional** in the
following specification are to be interpreted as described in IETF RFC 2119.
These key words appear in cap-first form throughout the document.

RFC 2119 keywords appear in this document in initial-capital form (Must,
Should, May, Must Not, Should Not). The semantic force is identical to the
all-uppercase form; the typographic choice follows Foundation editorial
convention across the GiFo-RFC 0140 family.

Content
=======

1. Introduction

2. Foundation-Internal Boundaries

3. Synthetic Envelope Recap

4. SAML 2.0 Bridge Binding

5. OIDC ID Token Bridge Binding

6. W3C VC / VP / EUDI Wallet Binding

7. Conformance Requirements

8. Security Considerations

9. Reservations for Foundation-Internal URN Namespaces

10. References

11. Acknowledgements

Appendixes
----------

Appendix A. Implementer Mapping Quickref

Appendix B. IETF XAA Tracking + Upstream-RFC Coordination

Appendix C. EUDI Wallet ARF Compliance Mapping (Issuer / Holder / Verifier)

Appendix D. LoA / Bridge-Trust Class Cross-Walk

Appendix E. Conformance Statement JSON Schema (v0.5)

Appendix F. Mirror-Symmetry Verification Matrix

1. Introduction
===============

1.1 Purpose
-----------

This RFC normatively defines the field-level projection from upstream identity
assertions (SAML 2.0 ``<Assertion>``, OIDC ID Token, W3C VP / VC including the
EUDI-Wallet ARF sub-profile) onto the GAuth synthetic identity-assertion
envelope consumed by Gimel Foundation services downstream. The envelope shape
is defined in RFC 0210 §6.1.1; this RFC defines how upstream assertion fields
populate it.

1.2 Design Principles
---------------------

a) **Bridge-issuer derivation.** Envelope ``issuer`` is always a
   Gimel-Foundation-namespaced URN derived deterministically from the upstream
   assertion's issuer and the bridge-binding cookbook (§9.1), never the raw
   upstream value.
b) **Mirror symmetry.** The §4 / §5 / §6 binding tables are structurally
   parallel: the same envelope field is populated from the analogue upstream
   field across protocol families. A downstream consumer cannot infer the
   protocol family from envelope shape alone, except via the
   ``<bridge-binding-id>`` tail of the ``issuer`` URN.
c) **Directory-resolved ``subject``.** Envelope ``subject`` is never taken
   from the assertion; it is always re-resolved against the local directory
   using the upstream NameID / ``sub`` / VC ``actor_object_id`` as lookup key.
   Forgery of the upstream NameID does not propagate.
d) **Audience as a gate, not a relay.** Upstream audience claims
   (``<AudienceRestriction>``, ``aud``, OpenID4VP ``client_id`` + ``aud``) are
   evaluated as the Resource-AS gate but are not propagated onto the envelope.
e) **Lifetime truncation.** Effective freshness is
   ``min(upstream-asserted-validity, §7.4-derived freshness floor)``.
f) **One-shot replay.** Every upstream assertion is single-use against the
   bridge; replay caches are protocol-specific (§4.1 / §5.1 / §6.4.2a / §8.5).
g) **Wallet-attestation cap.** §6 bridges Must surface wallet-attestation
   evaluation status on the envelope; absence caps ``bridge_trust_class`` per
   §6.6.4.

1.3 Terminology
---------------

.. list-table::
   :header-rows: 1
   :widths: 20 60 20

   * - Term
     - Definition
     - Range
   * - Bridge
     - The Foundation-internal projection service that consumes an upstream
       assertion and emits a synthetic envelope.
     - —
   * - Bridge-binding cookbook
     - A §9.1-registered identifier + operator-side configuration that fixes
       the upstream-protocol variant and the projection-table choices for a
       given deployment.
     - —
   * - Bridge-trust class
     - One of ``gimel-trust:assurance-{low, substantial, high, administrator}``.
     - §9.2
   * - Nonce Session Lifetime
     - Cookbook-declared persistence bound for the §6.4.2a replay record;
       default 15 minutes. Range **60 s ≤ x ≤ 24 h** (v0.5 floor raised from
       30 s per review-track-B #8 — sub-60s windows do not reliably complete
       OpenID4VP mobile-wallet handoffs). v0.5 Should ≤ 1 h unless cookbook
       documents a session-state-retention requirement justifying longer
       (per F7).
     - 60 s – 24 h
   * - Sourced VC
     - A VC whose ``credentialSubject`` or ``cnf`` materially populates
       ``principal_evidence``.
     - §6.3.2
   * - Synthetic envelope
     - The §6.1.1 envelope structure emitted by the bridge.
     - RFC 0210
   * - RFC 8785 string canonicalisation
     - Per RFC 8785 §3.2.2.2: a JSON string is canonicalised by serialising
       its Unicode codepoints with the RFC 8785 escape rules. A bare
       base64url-encoded signature value is therefore JCS-canonicalised as a
       single JSON-string scalar, **not** by wrapping it in an outer object.
       *(v0.5 — review-track-B #2.)*
     - —

1.4 In-Scope / Out-of-Scope Protocols
-------------------------------------

In scope: SAML 2.0 Web Browser SSO Profile bearer assertions, SAML 2.0 HoK
Profile, OIDC 1.0 ID Tokens (code / hybrid / implicit flow),
``draft-ietf-oauth-identity-assertion-authz-grant`` (XAA), OpenID4VP 1.0,
SD-JWT VC, SD-JWT VC + KB-JWT outside OpenID4VP (§6.6.2a, v0.4 admission),
W3C VP/VC 2.0, EUDI Wallet ARF v1.4 / v1.5 (forward-compat).

Explicitly out of scope: WS-Federation, CAS, Shibboleth extensions to
SAML-Core, ledger-anchored DIDs, mDoc-internal CBOR, PQC novel-primitive
binding rules (§2.4).

2. Foundation-Internal Boundaries
=================================

2.2 Cookbook vs RFC Boundary
----------------------------

Per-OP / per-tenant configuration lives in the bridge-binding cookbook (§9.1).
This RFC defines the schema of the cookbook surface, not the cookbook content
itself.

2.3 RFC 0210 Coordination
-------------------------

RFC 0210 v0.7 §6.1.1 (envelope shape), §6.6 (``bridge_emission`` audit event),
§7.1 (propagation bound), §7.4 (freshness floor) are normatively inherited.
RFC 0210 v0.8 coordination is tracked in Appendix B.2 and §12 OI.

3. Synthetic Envelope Recap
===========================

3.1 Field Inventory
-------------------

The synthetic envelope per RFC 0210 §6.1.1 carries: ``issuer``, ``subject``,
``issuedAt``, ``validUntil`` (optional, ≤ §7.4 bound),
``principal ∈ {direct, administrator-asserted, delegated}`` (§9.3),
``principal_evidence.*`` (§9.4). v0.5 retains v0.4 §9.4 reservations including
the v0.4-added ``holder_of_key_binding_type``, ``wallet_attestation_status``,
``delegator_*``, ``upstream_auth_time``. §6.6.2a (v0.4) populates these fields
identically to §6 OpenID4VP intake when the cookbook designates the SD-JWT VC
+ KB-JWT intake endpoint.

3.2 Mandatory Audit Coupling
----------------------------

Every envelope emission MUST be paired with a ``bridge_emission`` audit event
per RFC 0210 §6.6, carrying §6.9 (g) sourced-credential metadata when the
input is a §6 source. v0.5 retains the §9.5 transitional
``bridge_emission.x-rfc0119.*`` namespace pending RFC 0210 v0.8 (OI).

4. SAML 2.0 Bridge Binding
==========================

This section is normative.

4.1 Assertion Verification Preconditions
----------------------------------------

The bridge Must verify, in this order, before any projection:

a) XML-Signature over the ``<Assertion>`` per SAML-Core §5 using a key
   resolved through the cookbook-declared SAML-Metadata trust store (no
   ad-hoc trust);
b) ``<Conditions>/@NotBefore`` and ``@NotOnOrAfter`` admit the wall clock
   within the §4.5.2 clock-skew bound;
c) ``<SubjectConfirmation>/@Method`` is admitted per §4.7.1;
d) the assertion ``ID`` is not present in the §8.5 SAML replay cache.

4.2 ``<Issuer>`` → Envelope ``issuer``
--------------------------------------

4.2.1 URN Convention
~~~~~~~~~~~~~~~~~~~~

``urn:gimel:bridge:<bridge-binding-id>:<tenant-locator>`` where
``<bridge-binding-id>`` is one of §9.1 and ``<tenant-locator>`` is
cookbook-declared.

4.2.2 Derivation Function
~~~~~~~~~~~~~~~~~~~~~~~~~

Single derivation function across §4 / §5 / §6 (cookbook hashes upstream
EntityID / ``iss`` / anchor-VC ``issuer`` under a cookbook-fixed
canonicalisation; produces ``<tenant-locator>``). Cookbooks Must publish the
function or its inputs.

4.3 ``<Subject>`` Projection
----------------------------

4.3.1 NameID Formats
~~~~~~~~~~~~~~~~~~~~

Admitted: ``urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress``,
``urn:oasis:names:tc:SAML:2.0:nameid-format:persistent``,
``urn:oasis:names:tc:SAML:2.0:nameid-format:transient`` (with directory
resolution),
``urn:oasis:names:tc:SAML:1.1:nameid-format:X509SubjectName``.
``unspecified`` Rejected.

4.3.2 Directory Resolution (Normative)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Bridge Must use NameID as lookup key into the local directory; ``subject``
populated from directory result. NameID is **never** copied into ``subject``.

4.3.3 ``principal`` Default
~~~~~~~~~~~~~~~~~~~~~~~~~~~

``direct`` for end-user authentication ceremonies; ``administrator-asserted``
for cookbook-declared administrator ceremonies (RFC 0210 §4); ``delegated``
per §4.3.3a.

4.3.3a ``principal = delegated`` *(v0.3, retained)*
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Where the assertion carries OASIS delegation-profile attributes or RFC 8693
``act`` / ``may_act`` semantics inlined into SAML attributes, the bridge
populates ``principal_evidence.delegator_actor``,
``.delegator_actor_object_id``, ``.delegation_chain_position``. Cookbook §9.1
declares which SAML attribute URI carries the delegator NameID.

4.4 ``<AudienceRestriction>`` → Resource-AS Gate
------------------------------------------------

4.4.1 URI Type-Pin
~~~~~~~~~~~~~~~~~~

Audience values Must be URIs per RFC 3986. Opaque non-URI values Rejected.

4.4.2 Intersection Semantics
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Multiple ``<Audience>`` elements: bridge admits iff cookbook-declared
Resource-AS audience is in the intersection.

4.5 ``<Conditions>`` → ``issuedAt`` / Freshness
-----------------------------------------------

4.5.1 Lifetime Mapping
~~~~~~~~~~~~~~~~~~~~~~

``issuedAt = max(NotBefore, wall_clock - skew)``;
``validUntil ≤ min(NotOnOrAfter, issuedAt + §7.4 freshness floor)``.

4.5.2 Clock Skew
~~~~~~~~~~~~~~~~

60 seconds.

4.6 ``<AuthnContextClassRef>`` → Bridge-Trust Class
---------------------------------------------------

4.6.1 Default Mapping
~~~~~~~~~~~~~~~~~~~~~

Per Appendix D cross-walk; cookbook overrides per §7.1 (5).

4.6.2 Rejected Classes
~~~~~~~~~~~~~~~~~~~~~~

``PreviousSession``, ``unspecified`` Rejected outright (no ceremony evidence;
§7.3 item 4).

4.7 ``<SubjectConfirmation>`` → Holder Binding
----------------------------------------------

4.7.1 Admitted Methods
~~~~~~~~~~~~~~~~~~~~~~

``urn:oasis:names:tc:SAML:2.0:cm:bearer`` (with §4.1 verification),
``urn:oasis:names:tc:SAML:2.0:cm:holder-of-key`` (§4.7.3). ``sender-vouches``
Rejected.

4.7.2 Bearer Acceptance
~~~~~~~~~~~~~~~~~~~~~~~

Bearer assertions are accepted only when §4.4.1 / §4.4.2 / §4.5 / §8.5 are
satisfied.

4.7.3 Holder-of-Key (HoK)
~~~~~~~~~~~~~~~~~~~~~~~~~

Where ``Method = holder-of-key``, the bridge Must verify holder possession of
the key referenced by the embedded ``<KeyInfo>`` against the request-binding's
TLS channel-binding or signed-message proof per SAML-HoK-Profile 2.0, and
record the holder key thumbprint in
``principal_evidence.holder_of_key_thumbprint`` using one of:

-  **JWK path.** Where ``<KeyInfo>`` references a JWK or raw public key, the
   RFC 7638 JWK Thumbprint canonicalisation per §6.6.2 JWK path applies
   (32-byte SHA-256, base64url-encoded without padding).
-  **X.509 path.** Where ``<KeyInfo>`` references one or more
   ``<X509Certificate>`` elements, the leaf certificate (the certificate
   whose subject is the holder, identified per RFC 5280 path-building) is
   selected and hashed: SHA-256 over the DER encoding of the leaf
   certificate, base64url-encoded without padding (32-byte digest).

The X.509 path canonicalisation is bit-identical to OIDC §5.7a
``cnf.x5t#S256`` **only** when the DER bytes of the certificate in
``<KeyInfo>`` are identical to the DER bytes presented in the TLS handshake at
§5.7a evaluation. The same underlying key bound to different certificates
(cross-signing across CAs, mid-validity re-issuance, chain re-composition)
produces different thumbprints. **Cross-protocol-family thumbprint comparisons
are certificate-level, not key-level**, per §1.2 design-principle 8 (v0.5
sharpened wording). Implementations MUST NOT assume cross-family thumbprint
equality even when the underlying key material is identical, and MUST
discriminate via ``principal_evidence.holder_of_key_binding_type``.

The bridge Must set
``principal_evidence.holder_of_key_binding_type = "saml-hok"`` per §9.4.

5. OIDC ID Token Bridge Binding
===============================

This section is normative.

5.1 ID Token Verification Preconditions *(v0.4 + v0.5 escape valve — F1 / track-B #1)*
--------------------------------------------------------------------------------------

The bridge Must verify, in this order, before any projection:

a) ID Token signature using a key resolved through the OP's ``jwks_uri`` (no
   ad-hoc trust);
b) ``iss`` matches cookbook-declared OP and ``aud`` / ``azp`` admit the
   cookbook-declared Resource-AS audience per §5.4;
c) ``iat``, ``nbf``, ``exp`` admit the wall clock within the §5.5.3
   clock-skew bound;
d) replay-key precondition: the ID Token carries **at least one of**:
e) ``jti`` — a unique JWT identifier per RFC 7519 §4.1.7;
f) ``nonce`` — per OIDC-Core §3.1.3.7 (Required for implicit / hybrid flows,
   recommended for code flow);
g) cookbook-declared fallback key per §5.1.1 below;
h) the resulting replay key (computed per §8.5) is not present in the §8.5
   OIDC replay cache.

An ID Token that satisfies none of (d) sub-items Must be Rejected — the §8.5
replay-cache key would otherwise be empty and the cache would be a no-op.

5.1.1 Cookbook Replay-Key Fallback (Normative)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A bridge cookbook §9.1 MAY declare a per-OP ``oidc_replay_key_fallback`` for
upstream OPs whose ID Tokens omit both ``jti`` and ``nonce`` under the
OIDC-Core code-flow baseline (this is rare but standards-compliant). The
fallback admits one of:

-  ``c-hash-fallback`` — replay key is the deterministic tuple
   ``(iss, sub, iat, c_hash, aud, azp)``. Available only for code-flow ID
   Tokens that carry ``c_hash`` per OIDC-Core §3.3.2.11; ``c_hash`` is bound
   to the one-shot authorisation code and therefore provides per-issuance
   discrimination.
-  ``at-hash-fallback`` — replay key is
   ``(iss, sub, iat, at_hash, aud, azp)``. Available only for hybrid-flow ID
   Tokens that carry ``at_hash`` per OIDC-Core §3.3.2.10.
-  ``rp-injected-nonce-required`` — bridge Rejects unless the relying party
   has injected a ``nonce`` on the authorisation request. Operationally
   equivalent to (d)(``nonce``).

A bridge consuming an ID Token with neither ``jti`` nor ``nonce``, where the
cookbook has not declared a fallback, Rejects per (d). A bridge consuming such
an ID Token under a declared fallback computes the replay key per the fallback
rule and proceeds.

Conformance: the v0.5 §7.1 Conformance Statement Must publish
``oidc_replay_key_fallback`` per §5.1.1 if any cookbook entry uses it
(Appendix E). Bridges that do not use the fallback declare ``null``.

This closes the v0.4 interop gap where plain OIDC-Core code-flow ID Tokens
from OPs that do not emit ``jti`` (e.g., older PingFederate, Cognito user-pool
default, ADFS legacy hybrid) would be Rejected without recourse.

5.2 ``iss`` → Envelope ``issuer``
---------------------------------

URN derivation per §4.2.2 applied to the OIDC ``iss`` value.

5.3 ``sub`` / Profile Claims → ``principal_evidence.actor*``
------------------------------------------------------------

``sub`` → ``principal_evidence.actor_object_id``. Verified ``email`` (per
``email_verified = true``) preferred for ``actor``, falling back to
``preferred_username``, falling back to ``sub``. Directory resolution per
§4.3.2 populates ``subject``.

5.4 ``aud`` / ``azp`` → Resource-AS Gate
----------------------------------------

URI-typed per §4.4.1; ``aud`` may be array. ``azp`` Required when ``aud`` has
multiple values; cookbook-declared Resource-AS audience Must appear in ``aud``
and (if present) match ``azp``.

5.5 ``iat`` / ``nbf`` / ``exp`` → ``issuedAt`` / Freshness
----------------------------------------------------------

5.5.1 Lifetime Mapping
~~~~~~~~~~~~~~~~~~~~~~

Per §4.5.1 with ``iat``/``nbf``/``exp`` substituting for
``NotBefore``/``NotOnOrAfter``.

5.5.2 ``auth_time`` → ``principal_evidence.upstream_auth_time``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

v0.3 canonicalisation; carried.

5.5.3 Clock Skew
~~~~~~~~~~~~~~~~

60 seconds.

5.6 ``acr`` / ``amr`` → Bridge-Trust Class
------------------------------------------

5.6.1 ``acr`` Mapping
~~~~~~~~~~~~~~~~~~~~~

Per Appendix D; cookbook overrides per §7.1 (5).

5.6.2 ``amr`` Floor
~~~~~~~~~~~~~~~~~~~

RFC 8176 amr values establish a floor (cookbook-declared); cookbook may
downgrade but not silently below the §5.6.1 mapping minus one class. Default
floor table in cookbook annex.

5.7 Signature + Replay
----------------------

Per §5.1; replay key per §8.5.

5.7a Sender-Constrained ID Token Consumption *(track-B #4)*
-----------------------------------------------------------

Where the ID Token carries a ``cnf`` claim per RFC 7800, the bridge Must
consume it under one of two sender-constrained-token paths and populate
``principal_evidence.holder_of_key_binding_type ∈ {oidc-dpop, oidc-mtls}`` per
§9.4.

-  **DPoP path (``cnf.jkt``).** Per RFC 9449. The client presents a fresh
   DPoP proof JWT covering the **bridge's assertion-acceptance endpoint** —
   the URL at which the bridge accepts the OIDC ID Token for projection —
   with ``htm`` set to the HTTP method and ``htu`` set to the absolute URL of
   that endpoint per RFC 9449 §4.2. The bridge Must verify the DPoP proof
   signature against the key whose JWK Thumbprint matches ``cnf.jkt``, and
   record that thumbprint in
   ``principal_evidence.holder_of_key_thumbprint``. Cookbooks §9.1 Must
   declare the assertion-acceptance endpoint URL so RPs can populate ``htu``
   correctly. v0.5 pins this endpoint role explicitly (review track B #4) to
   avoid the v0.4 ambiguity where bridges were mis-implementing against
   ``/introspect``; bridges in this RFC's pattern consume ID Tokens at an
   assertion-acceptance endpoint, not at the introspection endpoint.
-  **mTLS path (``cnf.x5t#S256``).** Per RFC 8705. The bridge Must verify the
   TLS client certificate presented in the channel against the thumbprint in
   ``cnf.x5t#S256`` and record the same value in
   ``principal_evidence.holder_of_key_thumbprint``. The recorded value is the
   SHA-256(DER) of the TLS-presented leaf certificate; cross-family
   equivalence rules per §1.2(8) v0.5 apply.

The ``cnf`` policy is cookbook-declared per §8.11. The v0.4 enum collapse
``cnf-policy ∈ {required, not-required}`` is carried.

A ``cnf``-bearing ID Token consumed without wire-layer DPoP/mTLS proof
verification is non-conformant per §7.3 item 9.

6. W3C VC / VP / EUDI Wallet Binding
====================================

This section is normative.

6.1 VP Acceptance Preconditions
-------------------------------

The bridge Must verify, before projection:

a) the VP outer signature (or DI-Proof set) per W3C VCDM 2.0;
b) every sourced VC's issuer signature per VCDM 2.0;
c) ``validFrom`` / ``validUntil`` (or SD-JWT ``exp``) admit the wall clock
   within §6.5.3 skew;
d) ``credentialStatus`` of every sourced VC per §6.5.4;
e) holder binding per §6.6.2;
f) §6.4.2a replay-record check.

6.2 Anchor VC ``issuer`` → Envelope ``issuer``
----------------------------------------------

6.2.1 URN Derivation
~~~~~~~~~~~~~~~~~~~~

Per §4.2.2.

6.2.2 Admitted DID Methods (track-B #5)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The set of admitted DID methods for VC ``issuer`` resolution is governed by
§6.9 (e), which is authoritative. The list below is informative-only and
reflects the v0.5 baseline; if it diverges from §6.9 (e) the latter prevails.
(v0.4 carried both as parallel constraints, creating drift surface.)

Informative v0.5 admitted DID methods: ``did:web``, ``did:jwk``, ``did:key``
(multibase prefixes ``z6Mk*`` for Ed25519, ``zDna*`` for secp256k1, ``zQ3s*``
for secp256k1 compressed, ``z82L*`` / ``z2Da*`` / similar P-256 / P-384 per
``did:key`` Method Spec v0.7). Ledger-anchored DID methods (``did:ion``,
``did:ethr``, etc.) explicitly Rejected per §1.5.

6.3 ``credentialSubject`` Projection
------------------------------------

6.3.1 Directory Resolution
~~~~~~~~~~~~~~~~~~~~~~~~~~

Per §4.3.2 (inherited); ``subject`` resolved from directory, never copied
from VC.

6.3.2 Per-Claim Disposition
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Cookbook §9.1 declares per-VC-type disposition table mapping
``credentialSubject`` claims onto ``principal_evidence.actor``,
``.actor_object_id``, ``.pid_*`` sub-fields.

6.3.3 ``principal = delegated`` for VC
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Where the VP carries a ``MandateCredential`` alongside the anchor VC,
``principal_evidence.delegator_*`` is populated per §4.3.3a from the
MandateCredential's ``credentialSubject.delegator`` (cookbook-declared
sub-field name). RFC 8693 ``act`` / ``may_act`` semantics carried into the VC
layer when the VC is itself an OIDC-bridged credential.

6.4 OpenID4VP Wrapper
---------------------

6.4.1 ``client_id`` / ``aud`` → Resource-AS Gate
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

URI-typed per §4.4.1.

6.4.2 ``nonce`` Verification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

OpenID4VP ``nonce`` Must be bridge-issued (per OpenID4VP §6) and unmodified
in the VP.

6.4.2a Replay Record
~~~~~~~~~~~~~~~~~~~~

For every OpenID4VP response the bridge consumes, the bridge Must compute and
persist a **replay record** keyed on the OpenID4VP ``nonce``.

Record contents (Normative).

::

    replay_record[nonce] = {
      signatures:               set<bytes>,   # SHA-256 over canonicalised signature values
      acceptance_time_of_first: timestamp,    # set on initial record creation
      persisted_until:          timestamp,    # garbage-collection deadline
      cookbook_id:              string        # §9.1 bridge-binding-id
    }

Signature canonicalisation (Normative). Each VP-proof signature value (for
OpenID4VP responses carrying one or more VPs) or KB-JWT signature value (for
§6.6.2a intake) is canonicalised as follows:

1. Extract the signature value as a single base64url-encoded byte string.
2. Treat the value as a JSON-string scalar and canonicalise per RFC 8785
   §3.2.2.2 (string canonicalisation only — the value is *not* wrapped in an
   outer JSON object, *not* JCS-canonicalised over the surrounding proof
   block, *not* re-decoded from base64url before hashing).
3. Compute SHA-256 over the canonicalised JSON-string byte sequence.
4. Insert the resulting 32-byte digest into the ``signatures`` set.

Implementations MUST NOT JCS-canonicalise the whole VP-proof object (or
KB-JWT header+payload+signature triple) — doing so produces non-interoperable
hashes across implementations.

Lookup-on-receive (Normative). On receiving an OpenID4VP response under
``nonce = N``:

1. Compute the ``incoming_signatures`` set per the canonicalisation above
   (one entry per VP-proof signature in the response; cardinality ≥ 1).
2. Lookup ``replay_record[N]``.
3. If no record exists — accept (subject to §6.4.2 nonce-issuance check and
   §6.4.2a step 5 below), create the record with
   ``signatures = incoming_signatures``, ``acceptance_time_of_first = now``.
4. If a record exists —

   (a) Default behaviour: **Reject** with replay-detection error. v0.5
   default-rejects any second response under the same nonce, even when the
   incoming signatures do not intersect the persisted set, to prevent the
   v0.4 ambiguity where a compromised wallet could split a single logical
   presentation into two requests under one nonce.

   (b) Opt-in: multi-response-per-nonce. If the cookbook §9.1 declares
   ``multi_response_per_nonce: true`` (rare; e.g., progressive-disclosure
   flows), the v0.4 set-intersection semantics apply: Reject iff
   ``incoming_signatures ∩ persisted.signatures ≠ ∅``; otherwise merge
   ``incoming_signatures`` into ``persisted.signatures`` and update
   ``persisted_until`` per step 5.

5. Set ``persisted_until`` (Normative).

   ::

       persisted_until = min(
           now + nonce_session_lifetime,
           acceptance_time_of_first + 2 × nonce_session_lifetime
       )

   The second min-term caps the sliding window — a long-running session under
   ``multi_response_per_nonce`` cannot indefinitely defer garbage-collection
   by accreting new sub-presentations. Without the cap, an active
   24h-``nonce_session_lifetime`` session never garbage-collects, which is
   correct for replay-detection purposes but creates an unbounded
   persistent-state surface. The ``2 ×`` multiplier admits one full
   sliding-window extension and no more. OI-17 tracks formal calibration of
   the multiplier.

Persistence-bound rationale. ``nonce_session_lifetime`` is the relevant axis
because the threat is replay-within-session, not VC validity. A 5-year PID's
``validUntil`` is irrelevant to whether an OpenID4VP response can be
re-submitted under the same wallet-session nonce; the v0.3 mechanism that
keyed cache lifetime on ``validUntil`` is withdrawn.

Detection scope.

-  Full-response replay (same VPs, same nonce):
   ``incoming_signatures = persisted.signatures`` → intersection-non-empty →
   Rejected.
-  Subset replay (any one persisted signature re-submitted with new ones):
   intersection includes the re-submitted digest → Rejected.
-  Superset replay degenerates to subset.
-  Both detection branches require step 4(a) default — under 4(b) opt-in,
   the v0.4 set-intersection still catches signature-reuse.

A bridge that emits a synthetic envelope without computing and persisting the
§6.4.2a record, or that performs aggregate-hash comparison only (the v0.3
mechanism), is non-conformant per §7.3 item 8.

6.4.3 VP-Proof ``aud`` / ``domain``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Verified against cookbook-declared Resource-AS audience.

6.4.4 Presentation Definition Digest
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``SHA-256(JCS(presentation_definition))`` →
``principal_evidence.presentation_definition_digest``. DCQL request body
alternative per OpenID4VP 1.0 — same digest computed over the DCQL body.

6.5 ``validFrom``, ``validUntil``, ``credentialStatus`` → §8.4 Introspection-Freshness
--------------------------------------------------------------------------------------

6.5.1 Lifetime Mapping
~~~~~~~~~~~~~~~~~~~~~~

``issuedAt`` window plus freshness truncation per §7.4; effective bound
``min(§7.4, validUntil − issuedAt)``.

6.5.2 SD-JWT VC ``exp``
~~~~~~~~~~~~~~~~~~~~~~~

Where the source is an SD-JWT VC, ``exp`` substitutes for ``validUntil``.

6.5.3 Clock Skew
~~~~~~~~~~~~~~~~

60 seconds.

6.5.4 ``credentialStatus`` Resolution
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For each sourced VC the bridge Must resolve ``credentialStatus`` per W3C
Bitstring Status List v2.0 (or per IETF Token Status List when the cookbook
declares that profile) before emitting the envelope. A VC whose status entry
is set Must result in rejection of the entire VP.

Cache lifetime (Normative).

::

    cache_ttl =
       if HTTP Cache-Control includes no-cache OR max-age=0:
             0              # always re-fetch
       elif HTTP Cache-Control max-age is absent:
             min(RFC 0210 §7.1-Strict propagation bound, 300 seconds)
       else:
             min(HTTP Cache-Control max-age,
                 RFC 0210 §7.1-Strict propagation bound,
                 300 seconds)

A bridge that emits an envelope without resolving a sourced VC's
``credentialStatus``, or that consults a stale cache outside ``cache_ttl``,
is non-conformant.

Per-fleet shared cache (Normative). A bridge cookbook §9.1 MAY declare a
per-fleet shared status-list cache, subject to all of:

a) Eligible only for issuer-level status lists (URL is a function of
   ``(issuer, list-id)`` and not of any per-credential identifier;
   per-credential-keyed status URLs MUST NOT be cached cross-tenant — they
   leak verification-activity timing across tenants; cookbook MUST identify
   and exclude such URLs by pattern).
b) Coherence model declared: read-through with at-most-``cache_ttl``
   staleness; write-invalidation on issuer-side change notification where the
   issuer publishes a push channel.
c) Privacy posture declared: the set of *issuers* whose lists are cached is
   observable to any fleet member; cookbook MUST declare whether this is
   acceptable for the tenant population.

A bridge consulting a per-fleet cache that does not satisfy (a)–(c) is
non-conformant. OI-14 tracks possible v0.6 standardisation of the per-fleet
cache substrate.

6.6 Authentication Context, LoA and ``vct`` → Bridge-Trust Class; Holder Binding
--------------------------------------------------------------------------------

6.6.1 LoA / Authentication Context Mapping
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Cookbook-declared per §9.1; default table per Appendix D cross-walk. ARF LoA
``high`` plus a QEAA ``vct`` maps to ``gimel-trust:assurance-high``, subject
to the §6.6.4 wallet-attestation cap.

6.6.2 Holder Binding (Normative — VC analogue of §4.7.3)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Every VP consumed under §6 Must demonstrate cryptographic holder binding. The
bridge Must verify that the wallet holder controls the key material the
anchor VC's ``cnf`` claim binds to, per OpenID4VP §6 and (for SD-JWT VC)
``draft-ietf-oauth-sd-jwt-vc`` §4.

The bridge Must record the holder key thumbprint in
``principal_evidence.holder_of_key_thumbprint`` using one of the
canonicalisations of §4.7.3:

-  ``cnf.jwk`` path (typical for SD-JWT VC). RFC 7638 JWK Thumbprint over
   required members, base64url-encoded without padding.
-  ``cnf.x5c`` path (typical for X.509-bound enterprise wallets). SHA-256 of
   the DER encoding of the leaf certificate, base64url-encoded without
   padding.

Both paths yield a 32-byte digest with the same envelope shape. A bridge
cookbook §9.1 Must declare which path it canonicalises to when the anchor VC
admits both representations.

Additionally, the bridge Must set
``principal_evidence.holder_of_key_binding_type = "vc-holder-binding"`` per
§9.4.

Cross-protocol-family note. Per §1.2 design-principle 8, the §6.6.2
thumbprint values share canonicalisation with §4.7.3 (SAML HoK) and §5.7a
(OIDC DPoP ``cnf.jkt``) at the function level. They are not value-equivalent
across protocol families even when the underlying key material is identical
— the non-equivalence is **certificate-level** (cross-signing across CAs,
mid-validity re-issuance, chain re-composition between SAML ``<KeyInfo>``,
the VC ``cnf.x5c``, and the TLS handshake at §5.7a). v0.5 sharpens this: the
canonicalisation function is the same, but the inputs (which DER bytes)
routinely differ. The §4.7.3 v0.5 note applies symmetrically.

A VP whose holder-binding proof does not verify, or whose anchor VC carries
no ``cnf`` claim, Must be rejected. The bridge Must Not synthesise an
envelope from a bare VC delivered outside a VP wrapper, except per §6.6.2a.

6.6.2a SD-JWT VC + KB-JWT Outside OpenID4VP
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This subsection is normative. It admits an SD-JWT VC + Key-Binding JWT
(KB-JWT) presentation outside an OpenID4VP wrapper as a valid §6 input.

Applicability. Where a holder presents one-or-more SD-JWT VC + KB-JWT pairs
per ``draft-ietf-oauth-sd-jwt-vc`` §4.3 to a bridge endpoint that the
cookbook §9.1 designates for non-OpenID4VP SD-JWT VC intake, the bridge MAY
accept the presentation under §6 with the following replacements:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - OpenID4VP role
     - SD-JWT VC + KB-JWT analogue
   * - OpenID4VP response carrying one-or-more VPs
     - The set of SD-JWT VC + KB-JWT pairs in the HTTP request
   * - OpenID4VP ``nonce``
     - KB-JWT ``nonce`` claim — Must be identical across all pairs in one
       request
   * - OpenID4VP ``aud`` / ``client_id``
     - KB-JWT ``aud`` claim — Must be identical across all pairs
   * - VP-proof signature value(s) (§6.4.2a)
     - The KB-JWT signature values of all pairs in the request, as a
       signature-set of cardinality N
   * - §6.4.2a multi-VP replay record
     - §6.4.2a replay record keyed on the shared KB-JWT ``nonce``, carrying
       the N-element signature set

Constraints.

-  Holder binding (§6.6.2): each KB-JWT signature MUST verify against the
   key referenced by its accompanying SD-JWT VC's ``cnf`` claim.
-  Replay (§6.4.2a applied per the table above): KB-JWT signatures play the
   role of VP-proof signatures; full-response and subset replay both
   Rejected; cookbook-opt-in ``multi_response_per_nonce`` per §6.4.2a step
   4(b) applies symmetrically.
-  Wallet attestation (§6.6.4): applies identically; the request MAY carry a
   wallet attestation as a sibling SD-JWT VC of type ``WalletAttestation``
   (cookbook MUST declare the ``vct`` value).
-  Aggregation. A bridge accepting multiple SD-JWT VC + KB-JWT pairs in a
   single HTTP request MUST emit **one** synthetic envelope per request (not
   one per pair). The envelope's ``principal_evidence`` populates from the
   anchor pair (cookbook §9.1 declares anchor-pair selection rule);
   remaining pairs project as sibling-credential evidence under
   cookbook-namespaced ``principal_evidence.*`` sub-fields. This preserves
   §1.2(2) mirror-symmetry — a downstream consumer observing one envelope
   cannot infer whether the upstream was a multi-VP OpenID4VP response or a
   multi-pair §6.6.2a intake. OI-16 closed in v0.5 by this aggregation rule.
-  The KB-JWT-as-replay-key role is normatively explicit (v0.5 — nit): the
   KB-JWT signature is the replay-record signature for §6.6.2a intake;
   cookbooks MUST NOT substitute the SD-JWT issuer signature (which is not
   holder-bound to this presentation).

A cookbook that does NOT designate a non-OpenID4VP SD-JWT VC intake endpoint
retains the v0.3 default: SD-JWT VC outside OpenID4VP is Rejected.

6.6.3 Unholder-Bound EAAs Carried Alongside the Anchor
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

EAAs without their own holder-binding proof MAY be carried alongside the
anchor VC in the same VP. The VP-level holder-binding thumbprint is recorded
once for the entire VP.

6.6.4 Wallet Attestation Status
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

EUDI ARF v1.4 introduces, and ARF v1.5 makes mandatory for high LoA, a
wallet attestation: a wallet-issuer-signed attestation of the wallet
instance's secure-element posture. v0.5 of this RFC does not yet bind the
wallet-attestation claims field-by-field (deferred to v0.6 — OI-10), but it
Requires every §6 emission to surface the wallet-attestation evaluation
status on the envelope so that downstream PEPs can apply policy with full
visibility of the gap.

The bridge Must set ``principal_evidence.wallet_attestation_status``
(reserved in §9.4) to one of:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Value
     - Meaning
   * - ``verified``
     - VP carried a wallet attestation; bridge verified the signature against
       a Member-State Wallet-Issuer Trusted List per §6.9 (g); attestation
       passed.
   * - ``present-unverified``
     - VP carried a wallet attestation but bridge had no trust-list entry for
       the wallet issuer. Envelope emitted with degraded bridge-trust-class
       cap (Substantial).
   * - ``not-present``
     - VP did not carry a wallet attestation. Permitted in v0.5 under ARF
       v1.4 cookbook conformance; envelope emitted with degraded
       bridge-trust-class cap (Substantial).
   * - ``not-evaluated``
     - Bridge does not yet implement §6.6.4 evaluation. Permitted as a
       transitional state through v0.6. Envelope emitted with degraded
       bridge-trust-class cap (Substantial).

When the cookbook declares ARF v1.5 conformance, ``not-present`` and
``not-evaluated`` Must result in **rejection** for any anchor VC asserting
LoA ``high`` or QEAA ``vct``. When the cookbook declares ARF v1.4
conformance, the degraded-cap rule applies.

The Substantial cap is the binding-side floor. The ``present-unverified`` vs
``not-present`` distinction is preserved so operators can observe trust-list
coverage gaps versus posture-absent wallets.

Relationship to §7.3 (S1, carried). §6.6.4 imposes a Substantial cap at the
binding layer; a correctly-implemented bridge under v1.4 conformance
therefore never emits ``bridge_trust_class = high`` with
``wallet_attestation_status ∈ {not-present, not-evaluated}``. §7.3 item 11 is
the defence-in-depth conformance-test invariant against buggy
implementations that bypass §6.6.4. See §7.3 item 11 note (v0.5).

6.7 Selective Disclosure Restrictions (SD-JWT VC)
-------------------------------------------------

Bridge applies §6.3.2 only to *disclosed* claims; rejects VP if Required
claims missing; cookbook declares minimum disclosure set.

Over-disclosure. Claims the wallet *over*-discloses beyond the
cookbook-declared minimum set Must be discarded from the binding projection.
The bridge Must Not project over-disclosed claims into ``principal_evidence``,
Must Not persist them in the audit-event payload, and Must Not return them in
any downstream response. The bridge MAY emit an operational metric counting
over-disclosure incidents per cookbook; if such a metric is emitted, it Must
Not include claim values.

6.8 Data-Protection Posture
---------------------------

Cookbook-declared retention period (≤ 30 days) per RFC 0210 §6.8. Anchor PID
and EAA ``credentialSubject`` fields not promoted to ``principal_evidence``
Must Not be persisted beyond cookbook retention.

6.9 EUDI Wallet ARF Compliance Points
-------------------------------------

Forward-compat note. ARF v1.4 references are forward-compatible with ARF v1.5
except where v1.5 introduces additional requirements: (i) mandatory wallet
attestation for high LoA (§6.6.4 enforcement-tier); (ii) revised
cryptographic profile adds ML-DSA-44 placeholder for PQC migration (admitted
per §2.4 v0.5 in-scope standard-algorithm path); (iii) tightened Annex 6.5
minimum-disclosure (addressed by §6.7 / §6.9 (d)). Bridges Should re-evaluate
at ARF v1.5 final publication.

A bridge claiming §6 conformance for an EUDI Wallet input source Must
satisfy:

a) **Trust-list resolution.** Issuer signing keys via EU Member-State
   Trusted List per Regulation (EU) 2024/1183 and ARF v1.4 trust-list
   mechanism. Ad-hoc DID-document fetch (without trusted-list anchoring) is
   Not §6.9-conformant for EUDI inputs.

b) **PID provenance.** Anchor PID ``issuing_authority`` / ``issuing_country``
   on a member-state PID-Provider trusted list. PIDs not on a trusted list
   Must be rejected.

c) **QEAA recognition.** QEAA issuer on a QTSP Trusted List per eIDAS
   Art. 22; QEAA carries qualified electronic signature/seal per Art. 25 /
   35. Failure → downgrade to non-qualified EAA for §6.6.1 LoA assignment.

d) **Selective-disclosure conformance.** Cookbook minimum disclosure set
   Must Not exceed ARF Annex 6.5 data-minimisation guidance for the VC
   ``type``.

e) **Holder-binding key conformance (authoritative — v0.5).** This sub-item
   is the authoritative source for the admitted-key-algorithm set referenced
   by §6.2.2. ARF v1.4 baseline: EdDSA / Ed25519, ECDSA / P-256, ECDSA /
   P-384. ARF v1.5 adds ML-DSA-44. Other algorithms Rejected unless cookbook
   explicitly admits and the admission is consistent with the upstream ARF
   profile.

f) **Status-list anchoring.** Status list URI Must be reachable under the
   issuer's trusted-list-anchored origin; off-origin status lists Must be
   rejected.

g) **Audit-event coupling *(v0.4 transitional namespace; v0.5 wording —
   F6)*.** Each §6 envelope emission MUST be paired with an RFC 0210 §6.6
   ``bridge_emission`` audit event that carries the sourced credential
   metadata. Until RFC 0210 v0.8 reserves the canonical field names (OI-11),
   bridges MUST emit under the transitional namespace
   **``bridge_emission.x-rfc0119.*``** defined in §9.5. The transitional
   namespace is **intended to be bit-equivalent at v0.8 publication**; if
   v0.8 final diverges, the §9.5 table will be re-aligned via a v0.5.1
   errata or v0.6 normative pass (v0.5 wording — F6 — replaces v0.4's
   forward-promise "is bit-equivalent"). Required audit fields per §9.5:

   - The ``vct`` (or W3C ``type`` array) of every sourced VC.
   - The §6.4.4 Presentation-Definition digest.
   - The ``principal_evidence.wallet_attestation_status`` of §6.6.4.
   - ``phase2_evaluation.profile ∈ {ccpe-g, ccpe-g-nci, ccpe-g-ncp,
     ccpe-g-nco}`` per RFC 0210.

A bridge that fails any of (a)–(g) when handling an EUDI Wallet input source
is non-conformant for §6 against that source.

6.10 Worked Example (Non-Normative)
-----------------------------------

A minimal EUDI-PID example — full version in RFC 0420 v0.8 VC cookbook annex:

::

    Input VP (abridged):
       vp.verifiableCredential[0]:                       # anchor PID
          issuer: "https://pid-issuer.de.eudi-wallet.eu"
          type:      ["VerifiableCredential", "EudiPid"]
          validFrom: 2026-01-01T00:00:00Z
          validUntil: 2027-01-01T00:00:00Z
          credentialSubject:                             # selectively disclosed
              unique_identifier: "DE-PID-…"
              family_name: "Schmidt"
              given_name: "Anna"
              cnf: { jwk: { kty: "EC", crv: "P-256", … } }
        credentialStatus: { id: "https://pid-issuer.de.../status/42", … }
       vp.proof:                                         # holder binding
          nonce: <bridge-issued openid4vp nonce>
          jwt:       <signed by holder cnf.jwk>
      walletAttestation:                                 # present, verified (ARF v1.5 path)
          issuer: "https://wallet-issuer.de.eudi-wallet.eu"
          …
    Emitted synthetic envelope (relevant fields):
      issuer: urn:gimel:bridge:eudi-pid-wallet:pid-issuer.de.eudi-wallet.eu
       subject: <directory-resolved agent>
       principal: direct
       principal_evidence:
          actor_object_id: "DE-PID-…"
          actor: "Schmidt Anna"
          bridge_trust_class: gimel-trust:assurance-high
          holder_of_key_thumbprint: <JWK thumbprint of cnf.jwk>
          holder_of_key_binding_type: vc-holder-binding
          wallet_attestation_status: verified
          pid_issuing_authority: "Bundesdruckerei"
          pid_issuing_country: "DE"
          presentation_definition_digest: <SHA-256 / JCS>
       issuedAt: <bridge wall-clock, ≤ validUntil − §7.4 bound>

7. Conformance Requirements
===========================

This section is normative.

A bridge claims RFC 0119 v0.5 conformance by satisfying every Must / Required
clause of §4, §5 and §6 plus the items of §7.1 (1)–(20). v0.4-conformance
remains valid against the v0.4 binding set; v0.5 adds:

-  §5.1.1 cookbook escape-valve (no on-wire change unless cookbook opts in);
-  §6.4.2a step 4(a) default-reject of multi-response-per-nonce (tightens
   v0.4 default — operators using v0.4 set-intersection silently MUST either
   opt in via ``multi_response_per_nonce`` or accept the v0.5 stricter
   default);
-  §6.4.2a step 5 hard ceiling on ``persisted_until`` (operational — affects
   garbage-collection footprint, not protocol behaviour);
-  §6.6.2a aggregation (single envelope per multi-pair request — operators
   emitting one envelope per pair under v0.4 MUST migrate);
-  §1.3 floor raised 30s → 60s on ``nonce_session_lifetime``;
-  §6.2.2 / §6.9 (e) authoritativeness disentanglement (cosmetic).

7.1 Conformance Statement (machine-readable form per Appendix E)
----------------------------------------------------------------

A conforming bridge Must publish a Conformance Statement that declares:

1)  The protocol(s): SAML 2.0, OIDC, W3C VC (with EUDI sub-profile flag), or
    any combination.
2)  The bridge-binding cookbook identifier(s) (§9.1).
3)  The Resource-AS audience identifier URI (§4.4.1 type-pin applies).
4)  The signing-custody model per RFC 0210 §6.6.1.
5)  The ``acr``-to-bridge-trust-class table (§5.6.1) and ``amr``-floor table
    (§5.6.2). For §6 bridges, the LoA-to-bridge-trust-class table per §6.6.1.
6)  The clock-skew bound (≤ 60s per §4.5.2 / §5.5.3 / §6.5.3).
7)  The set of NameID-Format URIs accepted (§4.3.1).
8)  The set of ``<SubjectConfirmation>/@Method`` values accepted (§4.7.1).
9)  For §6 bridges: admitted DID methods (§6.2.2 informative + §6.9 (e)
    authoritative), admitted VC ``type`` / ``vct`` values (§6.3.2),
    trust-list mechanism (§6.9 (a)), minimum disclosure set per VC ``type``
    (§6.7), data-protection retention period (§6.8).
10) The ``wallet_attestation_status`` enforcement tier
    (``arf-v1.4-degraded-cap`` or ``arf-v1.5-required``) per §6.6.4.
11) Sender-constrained ID Token support: enumeration of admitted ``cnf``
    binding types (``oidc-dpop``, ``oidc-mtls``) per §5.7a, including (v0.5)
    the assertion-acceptance endpoint URL for DPoP ``htu`` pinning per
    §5.7a.
12) The ``delegator_*`` projection rule for ``principal = delegated``
    (§4.3.3a / §6.3.3).
13) The status-list cache scope (per-instance vs per-fleet shared) and, for
    shared, the coherence model, cross-tenant privacy posture, and
    per-credential-keyed exclusion pattern (§6.5.4).
14) Conformance Statement Must be published at the
    ``.well-known/gimel-bridge-conformance`` URL of the bridge's origin, in
    JSON form per Appendix E.
15) ``nonce_session_lifetime`` (§1.3, §6.4.2a) within **[60 s, 24 h]**
    (v0.5).
16) Bridge enforces signature-set membership replay check per §6.4.2a (not
    aggregate-hash).
17) Bridge rejects OIDC ID Tokens carrying neither ``jti`` nor ``nonce`` per
    §5.1 — **unless** §5.1.1 cookbook fallback is declared (v0.5).
18) Bridge emits ``bridge_emission.x-rfc0119.*`` per §6.9 (g) and §9.5 until
    RFC 0210 v0.8 lands.
19) §5.7a / §8.11 ``cnf-policy ∈ {required, not-required}``; v0.3
    ``recommended`` retired.
20) *(v0.5 new — F2, F3, F7, track-B #3, #4.)* §6.4.2a step 4 disposition
    (``multi_response_per_nonce: {true, false}``, default ``false``);
    §6.4.2a step 5 hard-ceiling multiplier (default 2); §6.6.2a
    single-envelope aggregation flag; §5.7a DPoP ``htu`` endpoint URL.

7.2 Conformance Vectors (Non-Normative)
---------------------------------------

Vector taxonomy carried from v0.4; v0.5 extends with:

-  *(v0.5)* §6.4.2a step 4(a) default-reject of second response under same
   nonce (acceptance under cookbook opt-in ``multi_response_per_nonce``).
-  *(v0.5)* §6.4.2a step 5 hard-ceiling: persisted_until cap at
   ``acceptance_time_of_first + 2 × nonce_session_lifetime`` exercised under
   long-running session.
-  *(v0.5)* §6.4.2a signature canonicalisation: JCS-over-string vs
   JCS-over-proof-object distinction — non-interoperability vector.
-  *(v0.5)* §6.6.2a multi-pair request: single-envelope emission verified vs
   v0.4 fan-out.
-  *(v0.5)* §5.1.1 cookbook fallback paths (``c-hash-fallback``,
   ``at-hash-fallback``, ``rp-injected-nonce-required``) — acceptance
   vectors under fallback declared; rejection vectors absent fallback.
-  *(v0.5)* §5.7a DPoP ``htu`` mis-pinning: rejection vector when proof
   binds to introspection endpoint URL rather than assertion-acceptance
   endpoint.
-  *(v0.5)* §1.3 sub-60s ``nonce_session_lifetime`` cookbook declaration:
   Conformance-Statement-validation rejection.

7.3 Negative Conformance
------------------------

A bridge that emits a synthetic envelope under any of the following
conditions is non-conformant:

1)  Envelope ``issuer`` does not follow the §4.2.1 URN convention.
2)  Envelope ``subject`` populated from the assertion / VP rather than from
    the directory (§4.3.2 / §6.3.1).
3)  Envelope ``issuedAt`` plus effective freshness bound exceeds upstream
    lifetime (§4.5.1, §5.5.1, §6.5.1).
4)  Envelope emitted from an assertion whose
    ``<SubjectConfirmation>/@Method`` is ``sender-vouches``, or whose
    ``<AuthnContextClassRef>`` is ``PreviousSession`` / ``unspecified``, or
    whose ``acr`` is ``0`` outside an administrator ceremony, or whose VP
    carries no holder-binding proof.
5)  Envelope ``principal`` contains a value not reserved by §9.3.
6)  Envelope emitted from a VP a sourced VC of which has a set
    ``credentialStatus``, or whose anchor VC ``issuer`` DID method is not
    admitted, or from an EUDI source failing any §6.9 (a)–(g) compliance
    point.
7)  ``principal = delegated`` emitted without ``delegator_actor_object_id``
    and ``delegation_chain_position`` (§4.3.3a / §6.3.3).
8)  OpenID4VP response (single-VP, multi-VP, or §6.6.2a SD-JWT VC + KB-JWT
    analogue) accepted without computing and persisting the §6.4.2a replay
    record, or without performing the signature-set membership check on
    incoming presentations.
9)  Sender-constrained ID Token (``cnf`` present) consumed without
    wire-layer DPoP/mTLS proof verification (§5.7a); for DPoP, including
    without verifying ``htu`` matches the bridge's assertion-acceptance
    endpoint URL per §5.7a v0.5.
10) §6 envelope emitted without ``wallet_attestation_status`` populated
    (§6.6.4).
11) §6 envelope emitted with ``bridge_trust_class = high`` while
    ``wallet_attestation_status ∈ {not-present, not-evaluated}`` under any
    cookbook enforcement tier (§6.6.4 cap bypass). **Motivation note (v0.5
    — track-B #6).** This item is a fuzz/mutation-testing invariant, not a
    behavioural rule for human implementers. A correctly-implemented bridge
    derives §6.6.4 then writes the envelope, never reverses the order. The
    invariant catches a hand-rolled bridge where envelope construction and
    §6.6.4 evaluation are decoupled in code review and the cap is silently
    lost in a refactor. Conformance tools that mutate envelope output to
    trigger this item are testing the *test harness*'s sensitivity to the
    inconsistency, not the bridge.
12) OIDC ID Token carrying neither ``jti`` nor ``nonce`` accepted,
    **unless** §5.1.1 cookbook fallback is declared and the fallback's
    preconditions (``c_hash`` or ``at_hash`` present, or RP-injected
    ``nonce``) are satisfied. *(v0.5 — F1.)*
13) §6 envelope emitted without paired ``bridge_emission.x-rfc0119.*`` audit
    event (§6.9 (g), §9.5), and without RFC 0210 v0.8 canonical fields once
    v0.8 is the published reference.
14) *(v0.5 new — F2.)* Second OpenID4VP response under the same nonce
    accepted when cookbook §9.1 has not declared
    ``multi_response_per_nonce: true`` (§6.4.2a step 4(a)).
15) *(v0.5 new — F3.)* Multiple synthetic envelopes emitted from a single
    §6.6.2a multi-pair HTTP request, violating §6.6.2a v0.5 aggregation
    rule.
16) *(v0.5 new — F7.)* ``nonce_session_lifetime`` declared outside
    [60 s, 24 h] per §1.3.

8. Security Considerations
==========================

This section is normative.

8.1 NameID / Subject Forgery
----------------------------

Directory-resolution requirement (§4.3.2) blocks forgery of ``subject`` via
assertion manipulation.

8.2 EntityID / VC-Issuer Hijack
-------------------------------

Cookbook-declared ``<bridge-binding-id>`` + tenant-locator derivation blocks
issuer hijack across cookbooks; cross-cookbook collision prevented by §9.1
reservation.

8.3 AudienceRestriction / OpenID4VP ``aud`` Bypass
--------------------------------------------------

URI-typed Resource-AS audience requirement (§4.4.1 / §5.4 / §6.4.1) plus
intersection semantics of §4.4.2 prevent bypass via mis-typed or opaque
audience strings.

8.4 ACR / LoA Downgrade
-----------------------

Cookbook-declared ``acr``-to-class tables make downgrade explicit. §6.6.4
wallet-attestation cap constrains the downgrade attacker further.

8.5 Bridge Replay
-----------------

An assertion verified once Must Not be re-used to emit a second envelope.

-  **SAML.** Replay key is the assertion's ``ID``. One-shot cache for ≥
   validity-window duration.
-  **OIDC.** Replay-key precedence:

   a. If ``jti`` is present, the replay key is ``jti`` *(no tuple computed)*.
   b. Else, if ``nonce`` is present, the replay key is the deterministic
      tuple ``(iss, sub, iat, nonce, aud, azp)`` — ``aud`` and ``azp`` are
      included so that refresh-grant re-issued ID Tokens with
      ``iat``-second-precision collisions across different audiences are not
      falsely conflated; the ``nonce`` carries per-request entropy.
   c. Else, if cookbook §5.1.1 fallback applies, the replay key is the
      cookbook-declared fallback tuple (e.g.,
      ``(iss, sub, iat, c_hash, aud, azp)`` for ``c-hash-fallback``).
   d. Else, the ID Token is Rejected at §5.1.

   The replay-cache key is therefore always non-empty for OIDC inputs that
   reach replay-check.

-  **VC / VP / SD-JWT VC + KB-JWT.** Per §6.4.2a: replay record keyed on
   ``nonce``, carrying the set of SHA-256 digests over RFC 8785 §3.2.2.2-
   canonicalised signature values (v0.5 explicit per track-B #2). Acceptance
   check is set-membership intersection; second-response-under-same-nonce
   default-rejects in v0.5 unless cookbook opts in (F2). Persistence bound
   is ``nonce_session_lifetime`` with hard ceiling per §6.4.2a step 5
   (track-B #3).

Absence of either an OpenID4VP ``nonce`` or a holder-binding proof signature
is itself a §6.6.2 / §6.4.2 rejection; absence of all of ``jti`` / ``nonce``
/ cookbook fallback inputs on OIDC inputs is a §5.1 rejection.

8.6 Bridge-as-Target
--------------------

RFC 0210 §6.6.3 SC10 defences inherited (paired ``bridge_emission`` audit
event, downstream ``directory_etag`` verification, emergency key rotation in
§7.1-Strict window).

8.7 Administrator-Asserted Trust Boundary
-----------------------------------------

Administrator-asserted bindings (``principal = administrator-asserted``)
carry ``gimel-trust:assurance-administrator`` and are subject to §6.6.4
administrator-override audit-event invariants of RFC 0210 §4.

8.8 Privacy and Data-Minimisation
---------------------------------

§6.7 over-disclosure-discard rule strengthens the floor.

8.9 Wallet Compromise
---------------------

A compromised EUDI Wallet can present a VP whose holder-binding proof
verifies but whose subject is an impersonation. Mitigation is *wallet-side*;
binding-side defence in depth is §6.6.4 + §6.6.1 high-assurance cap. Under
ARF v1.5 cookbook conformance, the bridge rejects a wallet-compromised VP
whenever the anchor asserts LoA ``high`` without ``verified`` wallet
attestation; under ARF v1.4, the envelope is capped at Substantial.

8.10 Out-of-Scope Threats
-------------------------

WS-Fed, Shibboleth extensions, CAS, ledger-anchored DIDs, mDoc-internal CBOR
(in scope for v0.6+ per OI-9), PQC-novel-primitive binding rules (§2.4).

8.11 Sender-Constrained Token Downgrade
---------------------------------------

An attacker stripping the ``cnf`` claim from an OIDC ID Token downgrades a
sender-constrained token to a bearer token. The bridge Must Not silently
accept such a stripped token if the cookbook §9.1 has declared the upstream
OP as ``cnf``-issuing.

Cookbook declaration enum: ``cnf-policy ∈ {required, not-required}``. Under
``required``, absence of ``cnf`` MUST result in rejection. Under
``not-required``, the bridge MAY accept tokens without ``cnf`` per OIDC-Core
1.0 baseline.

9. Reservations for Foundation-Internal URN Namespaces
======================================================

This section is normative.

9.1 Bridge-Binding Cookbook Identifiers
---------------------------------------

The Foundation reserves the following under
``urn:gimel:bridge:<bridge-binding-id>``. New identifiers Must be registered
with the Foundation before publication.

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Reserved ``<bridge-binding-id>``
     - Upstream Protocol(s)
     - Status
   * - ``entra-agent-id-tenant``
     - OIDC, SAML
     - Reserved — RFC 0210 worked example.
   * - ``okta-saml-org``
     - SAML
     - Reserved — RFC 0420 cookbook.
   * - ``okta-oidc-org``
     - OIDC
     - Reserved — RFC 0420 cookbook.
   * - ``pingfed-saml-realm``
     - SAML
     - Reserved.
   * - ``pingfed-oidc-realm``
     - OIDC
     - Reserved.
   * - ``adfs-saml-realm``
     - SAML
     - Reserved.
   * - ``auth0-tenant``
     - OIDC
     - Reserved.
   * - ``keycloak-realm``
     - OIDC, SAML
     - Reserved.
   * - ``eudi-pid-wallet``
     - W3C VP / OpenID4VP, SD-JWT VC, EUDI ARF
     - Reserved — EUDI PID anchor cookbook.
   * - ``eudi-eaa-wallet``
     - W3C VP / OpenID4VP, SD-JWT VC, EUDI ARF
     - Reserved — EUDI EAA / QEAA anchor cookbook.
   * - ``mdl-wallet``
     - W3C VP / OpenID4VP wrapping ISO/IEC 18013-5 mDL
     - Reserved — VP-layer projection; mDoc-internal CBOR in v0.6 per OI-9.
   * - ``corporate-vc-issuer-<tenant>``
     - W3C VP / OpenID4VP, ``did:web`` / ``did:key`` issuer
     - **Template identifier.** Each tenant deployment Must instantiate as
       ``corporate-vc-issuer-<tenant-locator>``. **Deployment-stability note
       (v0.5 — nit).** OI-8 carries a v0.6 proposal to collapse the template
       back into a single ``corporate-vc-issuer`` id with tenant
       disambiguation via ``<tenant-locator>`` in the URN tail. Early
       adopters of the v0.3 template form should be aware that the migration
       is mechanical (single-line ``<bridge-binding-id>`` rename in cookbook
       + URN tail re-derivation) but is a published-URN change. Operators
       may either deploy under the v0.3 template now and migrate at v0.6, or
       defer cookbook publication until v0.6 lands. §6.9 (a)–(c) EUDI-
       trust-list compliance replaced by cookbook's declared
       ``did:web``/``did:key`` allow-list per §8.2.

9.2 Bridge-Trust Class Vocabulary
---------------------------------

``gimel-trust:assurance-{low, substantial, high, administrator}`` reserved;
additions by RFC amendment only.

9.3 Reserved ``principal`` Values
---------------------------------

``direct``, ``administrator-asserted``, ``delegated``.

9.4 ``principal_evidence`` Sub-Field Names
------------------------------------------

The Foundation reserves the following sub-field names. A bridge cookbook
§9.1 May add cookbook-defined sub-fields under its cookbook-namespaced
prefix (e.g., ``principal_evidence.eudi_pid_wallet.<sub-field>``); it Must
Not redefine any of the reserved names.

Reserved sub-fields:

- ``principal_evidence.bridge_trust_class``
- ``principal_evidence.holder_of_key_thumbprint``
- ``principal_evidence.holder_of_key_binding_type``
- ``principal_evidence.wallet_attestation_status``
- ``principal_evidence.presentation_definition_digest``
- ``principal_evidence.pid_issuance_date``, ``pid_expiry_date``,
  ``pid_issuing_authority``, ``pid_issuing_country``
- ``principal_evidence.actor``, ``actor_object_id``
- ``principal_evidence.delegator_actor``, ``delegator_actor_object_id``,
  ``delegation_chain_position``
- ``principal_evidence.upstream_auth_time``

Inline JSON-Schema fragment (Normative). Implementations MUST conform to:

.. code-block:: json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://gimel-foundation.org/schemas/gifo-rfc-0119/v0.5/principal-evidence.json",
      "title": "principal_evidence reserved sub-fields",
      "type": "object",
      "properties": {
        "bridge_trust_class": {
          "enum": [
            "gimel-trust:assurance-low",
            "gimel-trust:assurance-substantial",
            "gimel-trust:assurance-high",
            "gimel-trust:assurance-administrator"
          ]
        },
        "holder_of_key_thumbprint": {
          "type": "string",
          "pattern": "^[A-Za-z0-9_-]{43}$",
          "description": "base64url-encoded SHA-256, 43 chars, no padding"
        },
        "holder_of_key_binding_type": {
          "enum": ["saml-hok", "oidc-dpop", "oidc-mtls", "vc-holder-binding"]
        },
        "wallet_attestation_status": {
          "enum": ["verified", "present-unverified", "not-present", "not-evaluated"]
        },
        "presentation_definition_digest": {
          "type": "string",
          "pattern": "^[A-Za-z0-9_-]{43}$"
        },
        "pid_issuance_date":          { "type": "string", "format": "date" },
        "pid_expiry_date":            { "type": "string", "format": "date" },
        "pid_issuing_authority":      { "type": "string" },
        "pid_issuing_country":        { "type": "string", "pattern": "^[A-Z]{2}$" },
        "actor":                      { "type": "string" },
        "actor_object_id":            { "type": "string" },
        "delegator_actor":            { "type": "string" },
        "delegator_actor_object_id":  { "type": "string" },
        "delegation_chain_position":  { "type": "integer", "minimum": 0 },
        "upstream_auth_time":         { "type": "integer", "minimum": 0 }
      },
      "additionalProperties": true,
      "description": "additionalProperties: true admits cookbook-namespaced sub-fields per §9.4 chapeau"
    }

A bridge that emits a reserved sub-field with a value violating the above
schema is non-conformant under §7.3.

9.5 Transitional Audit-Event Namespace ``bridge_emission.x-rfc0119.*``
----------------------------------------------------------------------

This section is normative. It defines a transitional namespace for §6
audit-event field reservations pending RFC 0210 v0.8 canonical reservation.

.. list-table::
   :header-rows: 1
   :widths: 30 15 25 30

   * - Transitional field
     - Type
     - RFC 0210 v0.8 canonical counterpart (planned)
     - Description
   * - ``bridge_emission.x-rfc0119.sourced_vct[]``
     - array of string
     - ``bridge_emission.sourced_vct[]``
     - SD-JWT VC ``vct`` values of all sourced VCs in the VP
   * - ``bridge_emission.x-rfc0119.sourced_type[]``
     - array of string
     - ``bridge_emission.sourced_type[]``
     - W3C VC ``type[]`` values of all sourced VCs
   * - ``bridge_emission.x-rfc0119.presentation_definition_digest``
     - string
     - ``bridge_emission.presentation_definition_digest``
     - SHA-256 / JCS digest of OpenID4VP Presentation Definition or DCQL
       request body
   * - ``bridge_emission.x-rfc0119.wallet_attestation_status``
     - enum
     - ``bridge_emission.wallet_attestation_status``
     - §6.6.4 status value

Migration rule (Normative). Once RFC 0210 v0.8 publishes with the canonical
reservations, bridges MUST emit under the canonical names. The transitional
namespace MUST remain accepted by downstream consumers for one minor revision
past v0.8 publication to allow rolling upgrade. OI-15 tracks the formal
migration window.

Bit-equivalence posture. The transitional fields above are intended to be
bit-equivalent to the planned v0.8 canonical fields at v0.8 publication. If
RFC 0210 v0.8 final diverges (renames a field, splits an array into discrete
fields, changes a type), this §9.5 table will be re-aligned via a v0.5.1
errata or v0.6 normative pass. v0.4's "is bit-equivalent" forward-promise
wording is retracted as unverifiable against an unpublished schema.

A bridge that emits under neither the transitional namespace (pre-v0.8) nor
the canonical names (post-v0.8) is non-conformant per §7.3 item 13. A bridge
MAY emit under both during the dual-acceptance window.

10. References
==============

10.1 Normative References
-------------------------

Gimel Foundation:

-  GiFo-RFC 0110 — GAuth Protocol Engine Architecture.
-  GiFo-RFC 0111 — GAuth Authorization Framework.
-  GiFo-RFC 0115 — Three-Layer Capability Framework (Vollmacht).
-  GiFo-RFC 0116 v2.2 — GAuth Interoperability.
-  GiFo-RFC 0117 v1.2 — GAuth PEP Interface.
-  GiFo-RFC 0140 v1.2 — G-AGT Integration Profile
   (``phase2_evaluation.profile``; §6.9 (g)).
-  GiFo-RFC 0210 v0.7 — CCPE-G IAM-Platform-Operated Pattern (envelope
   §6.1.1, audit §6.6, propagation §7.1, freshness §7.4 normatively
   inherited; see §12 OI-11 for v0.8 audit-schema coordination).

IETF:

-  RFC 2119, RFC 8174 — Keywords.
-  RFC 3986 — URI Generic Syntax (§4.4.1 type-pin).
-  RFC 5280 — X.509 Path-Building (§4.7.3 leaf selection).
-  RFC 7519 — JSON Web Token (§5.1 ``jti``).
-  RFC 7522 — SAML 2.0 Bearer Assertion Profile for OAuth 2.0.
-  RFC 7523 — JWT Bearer Assertion Profile for OAuth 2.0.
-  RFC 7638 — JSON Web Key (JWK) Thumbprint (§4.7.3, §5.7a, §6.6.2
   canonicalisation).
-  RFC 7800 — Proof-of-Possession Key Semantics for JWTs (§5.7a).
-  RFC 8176 — Authentication Method Reference Values (§5.6.2 default amr
   table).
-  RFC 8693 — OAuth 2.0 Token Exchange (§4.3.3a, §6.3.3 ``act`` /
   ``may_act`` for ``delegated``).
-  RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and
   Certificate-Bound Access Tokens (§5.7a mTLS path).
-  RFC 8785 — JSON Canonicalization Scheme — §3.2.2.2 string
   canonicalisation (§6.4.2a signature-value hashing; v0.5 explicit).
-  RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP) — §4.2
   ``htm``/``htu`` (§5.7a DPoP path).
-  ``draft-ietf-oauth-identity-assertion-authz-grant`` (XAA).
-  ``draft-ietf-oauth-selective-disclosure-jwt`` (SD-JWT) (§6.5.2, §6.7).
-  ``draft-ietf-oauth-sd-jwt-vc`` (SD-JWT VC) (§6.6.2, §6.6.2a Key-Binding
   JWT §4.3, §6.7).
-  ``draft-ietf-oauth-status-list`` (Token Status List) (§6.5.4
   alternative).

OASIS:

-  SAML-Core 2.0, SAML-Profiles 2.0, SAML-Metadata 2.0, SAML-AuthnContext
   2.0, SAML-HoK-Profile 2.0.

OpenID Foundation:

-  OpenID Connect Core 1.0 errata set 2 — §3.1.3.7 (``nonce``), §3.3.2.10
   (``at_hash``), §3.3.2.11 (``c_hash``).
-  OpenID4VCI 1.0 (informative).
-  OpenID4VP 1.0 (normative for §6.1, §6.4, §6.6).

W3C:

-  VCDM v2.0 (§6 throughout).
-  Bitstring Status List v2.0 (§6.5.4).
-  DIDs v1.0; ``did:web`` Method Spec; ``did:jwk`` Method Spec; ``did:key``
   Method Spec v0.7 — informative as of v0.5 §6.2.2 per track-B #5;
   authoritative algorithm set is §6.9 (e).

EU / eIDAS:

-  Regulation (EU) 2024/1183 (eIDAS 2.0).
-  eIDAS 2.0 ARF v1.4 (§6.9 (a)–(g) authoritative); ARF v1.5 forward-compat
   (§6.9 chapeau).
-  ETSI TS 119 612 — Trusted Lists (§6.9 (a)).

10.2 Informative References
---------------------------

-  GiFo-RFC 0118 — Management API.
-  GiFo-RFC 0420 v0.7 — CCPE-E (v0.8 SAML / VC cookbook annex).
-  IETF RFC 8032 — EdDSA (referenced by §6.9 (e)).
-  ISO/IEC 18013-5 — mDL (informative for ``mdl-wallet``; CBOR mapping in
   v0.6 OI-9).
-  DIF Presentation Exchange v2.0 (§6.4.4).
-  NIST SP 800-63-3 — Digital Identity Guidelines (IAL/AAL cross-walk in
   Appendix D).

11. Acknowledgements
====================

The Foundation thanks the IETF OAuth Working Group (XAA, SD-JWT, SD-JWT VC,
DPoP, OAuth-MTLS, Token-Exchange editors), the OpenID Foundation Digital
Credentials Protocols Working Group (OpenID4VP, OpenID4VCI), the W3C VC
Working Group, and the EU Commission's eIDAS Expert Group (ARF v1.4, v1.5
review draft). Sovereign-publication posture per RFC 0210 §17.1 retained.

Appendix A. Implementer Mapping Quickref
========================================

A.1 SAML 2.0 → Synthetic Envelope (Quickref)
--------------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 45 20

   * - SAML element
     - Target envelope field
     - Reference
   * - ``<Issuer>`` + EntityID
     - ``issuer`` (URN derived)
     - §4.2
   * - ``<Subject>/<NameID>`` (per format)
     - ``principal_evidence.actor`` or ``.actor_object_id``, or rejection
     - §4.3.1
   * - (directory introspection)
     - ``subject``
     - §4.3.2
   * - (ceremony context)
     - ``principal`` (default ``direct`` / ``administrator-asserted``)
     - §4.3.3
   * - Delegation-Profile attribute / cookbook source
     - ``principal_evidence.delegator_*``
     - §4.3.3a
   * - ``<AudienceRestriction>`` (URI typed per §4.4.1)
     - Resource-AS gate; not propagated
     - §4.4
   * - ``<Conditions>/@NotBefore``, ``@NotOnOrAfter``
     - ``issuedAt`` window + freshness truncation
     - §4.5
   * - ``<AuthnContextClassRef>``
     - ``principal_evidence.bridge_trust_class``
     - §4.6
   * - ``<SubjectConfirmation>/@Method``
     - accept (bearer / HoK) or reject
     - §4.7
   * - HoK key
     - ``principal_evidence.holder_of_key_thumbprint`` +
       ``.holder_of_key_binding_type = saml-hok`` (X.509 path: SHA-256(DER)
       of leaf in ``<KeyInfo>``; non-equivalent to §5.7a ``cnf.x5t#S256``
       when cert bytes differ — v0.5)
     - §4.7.3
   * - Signature, replay key (``ID``)
     - verification + one-shot replay cache
     - §4.1, §8.5

A.2 OIDC ID Token → Synthetic Envelope (Quickref)
-------------------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 45 20

   * - OIDC claim
     - Target envelope field
     - Reference
   * - ``iss``
     - ``issuer`` (URN derived)
     - §5.2
   * - ``sub``
     - ``principal_evidence.actor_object_id``
     - §5.3
   * - verified ``email`` / ``preferred_username`` / ``sub`` fallback
     - ``principal_evidence.actor``
     - §5.3
   * - (directory introspection)
     - ``subject``
     - §4.3.2 (inherited)
   * - (ceremony context)
     - ``principal`` (default ``direct`` / ``administrator-asserted``)
     - §4.3.3 (inherited)
   * - ``act`` / ``may_act`` (RFC 8693)
     - ``principal_evidence.delegator_*``
     - §4.3.3a
   * - ``aud``, ``azp``
     - Resource-AS gate (URI typed); not propagated
     - §5.4
   * - ``iat``, ``nbf``, ``exp``
     - ``issuedAt`` window + freshness truncation
     - §5.5.1
   * - ``auth_time``
     - ``principal_evidence.upstream_auth_time``
     - §5.5.2
   * - ``acr``
     - ``principal_evidence.bridge_trust_class``
     - §5.6.1
   * - ``amr``
     - bridge-trust class floor (RFC 8176 default)
     - §5.6.2
   * - ``cnf.jkt`` / ``cnf.x5t#S256``
     - ``principal_evidence.holder_of_key_thumbprint`` +
       ``.holder_of_key_binding_type ∈ {oidc-dpop, oidc-mtls}`` —
       cert-level non-equivalence with §4.7.3 X.509 path even at same
       underlying key per §1.2(8) v0.5
     - §5.7a
   * - ``jti`` (precedence 1) / ``nonce`` (precedence 2) / cookbook fallback
       (precedence 3)
     - replay-key key composition; absence of all three → reject
     - §5.1, §5.1.1, §8.5
   * - Signature, ``nonce``, ``at_hash``, ``c_hash``, ``jti``
     - verification + one-shot replay cache (precedence per §8.5 v0.5)
     - §5.1, §5.7, §8.5
   * - DPoP proof ``htu`` / ``htm``
     - Must bind to bridge **assertion-acceptance** endpoint (not
       introspection) per §5.7a v0.5
     - §5.7a

A.3 W3C VP / VC → Synthetic Envelope (Quickref)
-----------------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 30 50 20

   * - VP / VC element
     - Target envelope field
     - Reference
   * - Anchor VC ``issuer`` (URI or DID — ``did:web`` / ``did:jwk`` /
       ``did:key``; algorithm set authoritative per §6.9 (e))
     - ``issuer`` (URN derived)
     - §6.2
   * - Anchor VC ``credentialSubject`` (per §6.3.2 disposition)
     - ``principal_evidence.actor``, ``.actor_object_id``, ``.pid_*``
     - §6.3.2
   * - (directory introspection)
     - ``subject``
     - §6.3.1 / §4.3.2 (inherited)
   * - (ceremony context)
     - ``principal`` (default ``direct`` / ``administrator-asserted``)
     - §6.3.3 / §4.3.3 (inherited)
   * - Mandate-Credential carried alongside anchor
     - ``principal_evidence.delegator_*``
     - §6.3.3
   * - OpenID4VP ``client_id``, VP-proof ``aud`` / ``domain``
     - Resource-AS gate; not propagated
     - §6.4.1 / §6.4.3
   * - OpenID4VP ``nonce``, VP-proof ``nonce``
     - nonce verification; not propagated
     - §6.4.2
   * - OpenID4VP response (single-VP / multi-VP / §6.6.2a multi-pair)
     - replay record per §6.4.2a v0.5: signature value canonicalised per RFC
       8785 §3.2.2.2 string canonicalisation, signature-set membership
       check, default-reject second response unless cookbook opts in,
       persisted_until hard-ceiling cap
     - §6.4.2a
   * - SD-JWT VC + KB-JWT (non-OpenID4VP intake, cookbook-designated)
     - §6.6.2a v0.5 aggregation: single envelope per multi-pair HTTP request
     - §6.6.2a
   * - Presentation Definition / DCQL request body
     - ``principal_evidence.presentation_definition_digest``
     - §6.4.4
   * - ``validFrom``, ``validUntil``, SD-JWT ``exp``, ``credentialStatus``
     - ``issuedAt`` window + freshness truncation; status-list cache rule
       per §6.5.4
     - §6.5
   * - LoA / ``vct`` (QEAA) / OpenID4VP ``acr``-equivalent
     - ``principal_evidence.bridge_trust_class``
     - §6.6.1
   * - Holder-binding proof (``cnf`` + VP-proof signature or KB-JWT)
     - ``principal_evidence.holder_of_key_thumbprint`` +
       ``.holder_of_key_binding_type = vc-holder-binding``; cert-level
       non-equivalence with §5.7a / §4.7.3 X.509 paths per §1.2(8) v0.5
     - §6.6.2
   * - Wallet attestation
     - ``principal_evidence.wallet_attestation_status`` (cap rule per
       §6.6.4)
     - §6.6.4
   * - Over-disclosed claims
     - discarded; Not projected
     - §6.7
   * - EUDI trust-list / QEAA recognition
     - §6.9 (a)–(g) compliance points
     - §6.9
   * - VP signature, OpenID4VP ``nonce``, holder-binding proof
     - verification + signature-set replay record
     - §6.1, §6.4.2a, §6.6.2, §8.5

Appendix B. IETF XAA Tracking + Upstream-RFC Coordination
=========================================================

B.1 IETF XAA Tracking
---------------------

1) Editorial re-sync pass at each XAA milestone (recurring).
2) No Foundation contribution; XAA cited as normative reference.
3) RFC 0119 sits above XAA at the field-projection layer; bridges
   implementing XAA at the wire still need RFC 0119 §4 / §5.

Point (1) extends to OpenID4VP / OpenID4VCI / SD-JWT / SD-JWT VC / DPoP /
OAuth-MTLS / Token-Exchange milestones. Same procedure.

B.2 RFC 0210 v0.8 Coordination
------------------------------

RFC 0210 v0.8 §6.1.1 should acquire normative cross-reference to RFC 0119
§4 / §5 / §6. §13.10 cookbook should reduce to a ~3-page consumer sketch.
RFC 0210 v0.8 §6.6 ``bridge_emission`` schema reservations per §12 OI-11 /
§9.5 of this RFC.

B.3 RFC 0420 v0.8 Coordination
------------------------------

RFC 0420 v0.8 SAML / VC cookbooks should reference RFC 0119 §4 / §6 for
field-level binding; cookbooks become operational guidance, not field-level
specification. New v0.6 cookbook slot for the mDoc CBOR worked example
(OI-9 promotion).

Appendix C. EUDI Wallet ARF Compliance Mapping
==============================================

This appendix maps §6.9 verifier-side compliance points onto RFC 0116 §11
issuer-side and onto the EUDI Wallet App holder-side responsibilities.

.. list-table::
   :header-rows: 1
   :widths: 20 25 25 30

   * - ARF v1.4 / v1.5 area
     - RFC 0116 §11 (Issuer)
     - EUDI Wallet App (Holder)
     - RFC 0119 §6 / §6.9 (Verifier)
   * - Trust-list anchoring of issuer keys
     - §11.1 — issuer registers via Member-State trusted list when
       QEAA-targeting
     - Resolves trusted-list status of received credential issuers
     - §6.9 (a) — bridge resolves via Member-State trusted list
   * - PID provenance
     - n/a
     - Holds member-state-issued PID; presents on demand
     - §6.9 (b) — anchor PID ``issuing_authority`` on PID-Provider trusted
       list
   * - QEAA recognition
     - §11.1 (a)–(d) — QTSP registration
     - Holds QEAA; distinguishes from non-qualified EAA in UI
     - §6.9 (c) — QTSP status check
   * - W3C VCDM 2.0 conformance
     - §6 / §11.2
     - Stores per VCDM 2.0; presents per OpenID4VP
     - §6.1 + §6.5; status list per §6.5.4
   * - Selective disclosure
     - §7 — SD-JWT VC issuance
     - Computes per-claim disclosures per verifier's Presentation Definition
     - §6.7 — enforces minimum disclosure; discards over-disclosure
   * - Holder-binding key algorithms
     - §11.3 — issuer issues against ``cnf`` keys per ARF profile
     - Generates / stores key in secure element; signs holder-binding proof
       or KB-JWT
     - §6.6.2 + §6.6.2a + §6.9 (e) authoritative — rejects holder-binding
       keys outside ARF profile
   * - Wallet attestation
     - n/a
     - Holds wallet-issuer-signed attestation; presents alongside VP
     - §6.6.4 — surfaces status; caps bridge-trust class when unverified
   * - Status-list anchoring
     - §6.5 + §11.2 — issuer hosts on issuer-anchored origin
     - n/a
     - §6.9 (f) — rejects off-origin status lists
   * - Audit / forensic reconstruction
     - §10 issuance audit
     - Optional wallet-side presentation log per ARF
     - §6.9 (g) — paired ``bridge_emission`` (transitional namespace per
       §9.5 until v0.8)

A bridge operating downstream issuance (RFC 0116) and upstream verification
(this RFC) on the same physical service is permitted but Must conform
separately on each side.

Appendix D. LoA / Bridge-Trust Class Cross-Walk
===============================================

This appendix is informative.

.. list-table::
   :header-rows: 1
   :widths: 22 12 8 8 25 25

   * - Bridge-Trust Class
     - eIDAS LoA
     - NIST IAL
     - NIST AAL
     - OIDC ``acr`` examples
     - VP / VC LoA indicator
   * - ``gimel-trust:assurance-low``
     - Low
     - IAL1
     - AAL1
     - ``urn:mace:incommon:iap:bronze``, ``eidas-low``, plain ``pwd``
       ``amr``
     - EUDI ARF ``low``; anchor VC without LoA indicator and not a QEAA
   * - ``gimel-trust:assurance-substantial``
     - Substantial
     - IAL2
     - AAL2
     - ``urn:mace:incommon:iap:silver``, ``eidas-substantial``, ``mfa``,
       ``otp``-class ``amr``
     - EUDI ARF ``substantial``; OpenID4VP ``mfa`` ``acr``-equivalent.
       **(v0.5 note — F8 / nit.)** This row is the cap-target value when a
       high-LoA presentation falls under the §6.6.4 cap rule.
   * - ``gimel-trust:assurance-high``
     - High
     - IAL2/3
     - AAL3
     - ``eidas-high``, ``phr``, ``phrh``, hardware-key ``amr`` ``hwk``
     - EUDI ARF ``high``; QEAA ``vct``; OpenID4VP ``phr``/``phrh``
       ``acr``-equivalent — **capped at Substantial when
       ``wallet_attestation_status ∉ {verified}``** per §6.6.4
   * - ``gimel-trust:assurance-administrator``
     - n/a
     - n/a
     - n/a
     - (no user-authentication event; administrator-asserted ceremony per
       RFC 0210 §4)
     - (administrator-initiated; LoA Indicators on the VC are ignored under
       §6.6.1 administrator override)

Notes (informative).

-  eIDAS LoA / NIST AAL alignment is not bijective. Cookbooks May refine per
   upstream tenant.
-  ``gimel-trust:assurance-administrator`` is orthogonal to user-facing
   assurance scales.
-  Wallet-attestation cap (high-row footnote) is a binding-side floor;
   downstream PEPs may apply additional caps.

Appendix E. Conformance Statement JSON Schema
=============================================

This appendix is normative. The Conformance Statement of §7.1 Must be
published at ``https://<bridge-origin>/.well-known/gimel-bridge-conformance``
as ``application/json`` conformant to the following JSON Schema (Draft
2020-12).

.. code-block:: json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://gimel-foundation.org/schemas/gifo-rfc-0119/v0.5/conformance-statement.json",
      "title": "GiFo-RFC 0119 v0.5 Bridge Conformance Statement",
      "type": "object",
      "required": [
        "rfc_version",
        "protocols",
        "cookbooks",
        "resource_as_audience_uri",
        "signing_custody_model",
        "clock_skew_seconds",
        "delegator_projection_rule",
        "audit_namespace"
      ],
      "properties": {
        "rfc_version": { "const": "0119-v0.5" },
        "protocols": {
          "type": "array",
          "items": { "enum": ["saml-2.0", "oidc-1.0", "w3c-vc-vp"] },
          "minItems": 1, "uniqueItems": true
        },
        "cookbooks": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["bridge_binding_id", "upstream_protocols"],
            "properties": {
              "bridge_binding_id": { "type": "string", "pattern": "^[a-z0-9-]+$" },
              "upstream_protocols": {
                "type": "array",
                "items": { "enum": ["saml", "oidc", "w3c-vp", "sd-jwt-vc-kb-jwt"] },
                "minItems": 1
              },
              "multi_response_per_nonce": {
                "type": "boolean", "default": false,
                "description": "v0.5 §6.4.2a step 4 opt-in"
              },
              "oidc_replay_key_fallback": {
                "type": ["string", "null"],
                "enum": ["c-hash-fallback", "at-hash-fallback", "rp-injected-nonce-required", null],
                "description": "v0.5 §5.1.1"
              },
              "cnf_policy": {
                "enum": ["required", "not-required"],
                "description": "v0.4 §5.7a / §8.11"
              }
            }
          },
          "minItems": 1
        },
        "resource_as_audience_uri": { "type": "string", "format": "uri" },
        "signing_custody_model": {
          "enum": ["foundation-managed", "user-self-hosted", "platform-managed"]
        },
        "clock_skew_seconds": { "type": "integer", "minimum": 0, "maximum": 60 },
        "nonce_session_lifetime_seconds": {
          "type": "integer", "minimum": 60, "maximum": 86400,
          "description": "v0.5 §6.4.2a replay-cache persistence bound; floor raised from 30 s in v0.4 per track-B #8"
        },
        "persisted_until_ceiling_multiplier": {
          "type": "integer", "minimum": 2, "maximum": 10, "default": 2,
          "description": "v0.5 §6.4.2a step 5 hard-ceiling multiplier"
        },
        "audit_namespace": {
          "type": "array",
          "items": { "enum": ["x-rfc0119", "rfc0210-v0.8-canonical"] },
          "minItems": 1, "maxItems": 2, "uniqueItems": true,
          "description": "v0.5 §9.5: dual-emission permitted during transition window"
        },
        "acr_to_bridge_trust_class_overrides": {
          "type": "object",
          "additionalProperties": {
            "enum": [
              "gimel-trust:assurance-low",
              "gimel-trust:assurance-substantial",
              "gimel-trust:assurance-high",
              "gimel-trust:assurance-administrator",
              "REJECT"
            ]
          }
        },
        "amr_floor_overrides": {
          "type": "object",
          "additionalProperties": {
            "enum": [
              "gimel-trust:assurance-low",
              "gimel-trust:assurance-substantial",
              "gimel-trust:assurance-high"
            ]
          }
        },
        "loa_to_bridge_trust_class_overrides": {
          "type": "object",
          "additionalProperties": {
            "enum": [
              "gimel-trust:assurance-low",
              "gimel-trust:assurance-substantial",
              "gimel-trust:assurance-high"
            ]
          }
        },
        "nameid_formats_accepted": {
          "type": "array",
          "items": { "type": "string", "format": "uri" }
        },
        "subject_confirmation_methods_accepted": {
          "type": "array",
          "items": {
            "enum": [
              "urn:oasis:names:tc:SAML:2.0:cm:bearer",
              "urn:oasis:names:tc:SAML:2.0:cm:holder-of-key"
            ]
          }
        },
        "vc_did_methods_admitted": {
          "type": "array",
          "items": { "enum": ["did:web", "did:jwk", "did:key"] }
        },
        "vc_types_admitted": { "type": "array", "items": { "type": "string" } },
        "trust_list_mechanism": {
          "enum": ["eu-member-state-trusted-list", "cookbook-allow-list", "other"]
        },
        "minimum_disclosure_set_per_vc_type": {
          "type": "object",
          "additionalProperties": { "type": "array", "items": { "type": "string" } }
        },
        "data_protection_retention_days": {
          "type": "integer", "minimum": 1, "maximum": 30
        },
        "wallet_attestation_enforcement_tier": {
          "enum": ["arf-v1.4-degraded-cap", "arf-v1.5-required"]
        },
        "sender_constrained_token_support": {
          "type": "object",
          "required": ["dpop", "mtls"],
          "properties": {
            "dpop": { "enum": ["required", "not-required", "not-supported"] },
            "mtls": { "enum": ["required", "not-required", "not-supported"] },
            "dpop_assertion_acceptance_endpoint_url": {
              "type": "string", "format": "uri",
              "description": "v0.5 §5.7a track-B #4: pinned URL for DPoP `htu` validation"
            }
          }
        },
        "delegator_projection_rule": {
          "type": "object",
          "required": ["saml", "oidc", "vc"],
          "properties": {
            "saml": { "type": "string" },
            "oidc": { "type": "string" },
            "vc":   { "type": "string" }
          }
        },
        "status_list_cache_scope": {
          "type": "object",
          "required": ["scope"],
          "properties": {
            "scope": { "enum": ["per-instance", "per-fleet-shared"] },
            "coherence_model": { "type": "string" },
            "cross_tenant_privacy_posture": { "type": "string" },
            "per_credential_keyed_exclusion_pattern": { "type": "string" }
          }
        },
        "sd_jwt_vc_kb_jwt_intake_endpoint": {
          "type": "string",
          "format": "uri",
          "description": "v0.4 §6.6.2a; v0.5 aggregation rule applies when set"
        },
        "published_at": { "type": "string", "format": "date-time" },
        "contact": { "type": "string", "format": "email" }
      },
      "allOf": [
        {
          "if": { "properties": { "protocols": { "contains": { "const": "oidc-1.0" } } } },
          "then": {
            "required": ["sender_constrained_token_support"],
            "description": "v0.5 F4: OIDC-bearing bridges must declare cnf policy surface"
          }
        },
        {
          "if": { "properties": { "protocols": { "contains": { "const": "w3c-vc-vp" } } } },
          "then": {
            "required": [
              "wallet_attestation_enforcement_tier",
              "vc_did_methods_admitted",
              "trust_list_mechanism",
              "nonce_session_lifetime_seconds",
              "status_list_cache_scope"
            ],
            "description": "v0.5 F4: VC-bearing bridges must declare §6 surface"
          }
        },
        {
          "if": { "properties": { "protocols": { "contains": { "const": "saml-2.0" } } } },
          "then": {
            "required": [
              "nameid_formats_accepted",
              "subject_confirmation_methods_accepted"
            ],
            "description": "v0.5 F4: SAML-bearing bridges must declare §4 surface"
          }
        }
      ]
    }

A bridge that publishes a Conformance Statement that does not validate
against this schema is non-conformant under §7.1 (14). The Foundation's
Conformance Lab will publish an online validator alongside the v0.5 release.

Appendix F. Mirror-Symmetry Verification Matrix *(carried with v0.5 row updates)*
=================================================================================

This appendix is informative.

.. list-table::
   :header-rows: 1
   :widths: 22 18 22 22 16

   * - Envelope field
     - SAML source
     - OIDC source
     - VC / VP source
     - Symmetry status
   * - ``issuer``
     - EntityID via §4.2.2
     - ``iss`` via §5.2 → §4.2.2
     - anchor VC ``issuer`` via §6.2.2
     - ✓ symmetric, single derivation function
   * - ``subject``
     - directory introspection
     - directory introspection
     - directory introspection
     - ✓ symmetric, never from assertion
   * - ``principal`` (``direct``/``admin``/``delegated``)
     - §4.3.3 + §4.3.3a
     - inherited + RFC 8693 source
     - §6.3.3 + Mandate-Credential
     - ✓ symmetric
   * - ``principal_evidence.actor``
     - NameID per §4.3.1
     - verified ``email`` / ``preferred_username`` / ``sub``
     - PID ``family_name``+``given_name``
     - ✓ symmetric
   * - ``principal_evidence.actor_object_id``
     - persistent NameID
     - ``sub``
     - PID ``unique_identifier``
     - ✓ symmetric
   * - ``principal_evidence.bridge_trust_class``
     - ``AuthnContextClassRef`` table
     - ``acr`` table + ``amr`` floor
     - LoA / ``vct`` / VP ``acr``-equiv table
     - ✓ symmetric per Appendix D
   * - ``principal_evidence.holder_of_key_thumbprint``
     - SAML HoK X.509 path (SHA-256(DER) of leaf in ``<KeyInfo>``)
     - DPoP ``cnf.jkt`` / mTLS ``cnf.x5t#S256`` (TLS-handshake leaf)
     - VC holder binding / KB-JWT (``cnf.jwk`` / ``cnf.x5c``)
     - ◐ canonicalisation-function-symmetric; **value not bit-identical
       across families even for same key** (cert-level non-equivalence per
       §1.2(8) v0.5); discriminate via ``holder_of_key_binding_type``
   * - ``principal_evidence.holder_of_key_binding_type``
     - ``saml-hok``
     - ``oidc-dpop`` / ``oidc-mtls``
     - ``vc-holder-binding``
     - ✓ symmetric, explicit discriminator
   * - ``principal_evidence.wallet_attestation_status``
     - n/a
     - n/a
     - §6.6.4
     - ◦ §6-only by construction
   * - ``principal_evidence.upstream_auth_time``
     - ``<AuthnStatement>/@AuthnInstant``
     - ``auth_time``
     - VP ``iat`` / wallet session timestamp
     - ✓ symmetric
   * - Envelope cardinality per request (v0.5)
     - 1 per assertion
     - 1 per ID Token
     - **1 per HTTP request** (multi-VP OpenID4VP or multi-pair §6.6.2a both
       aggregate per v0.5 F3)
     - ✓ symmetric — consumer cannot infer protocol family from envelope
       count
   * - Replay key
     - ``ID``
     - ``jti`` (precedence 1) / ``(iss,sub,iat,nonce,aud,azp)`` (2) /
       cookbook fallback (3) — v0.5
     - nonce-keyed signature-set membership per §6.4.2a v0.5
     - ✓ symmetric in shape (one-shot cache); per-protocol key composition

Cells marked ◦ are documented gaps where mirror-symmetry does not apply by
construction. Cells marked ◐ are envelope-field-symmetric but
value-non-equivalent across families per §1.2(8) v0.5.

***

Disclaimer: ALL DOCUMENTS AND THE INFORMATION CONTAINED THEREIN ARE PROVIDED
ON AN "AS IS" BASIS AND THE CONTRIBUTOR, THE ORGANIZATION THEY REPRESENT OR
ARE SPONSORED BY (IF ANY), THE GIMEL FOUNDATION, AND ANY APPLICABLE MANAGERS
OF ALTERNATE DOCUMENT STREAMS, DISCLAIM ALL WARRANTIES, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO ANY WARRANTY THAT THE USE OF THE INFORMATION
THEREIN WILL NOT INFRINGE ANY RIGHTS OR ANY IMPLIED WARRANTIES OF
MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE.

PRODUCT NAMES, TRADEMARKS, AND REGISTERED TRADEMARKS REFERENCED IN THIS
DOCUMENT ARE THE PROPERTY OF THEIR RESPECTIVE OWNERS AND ARE USED FOR
IDENTIFICATION PURPOSES ONLY. NO ENDORSEMENT IS IMPLIED.

***
