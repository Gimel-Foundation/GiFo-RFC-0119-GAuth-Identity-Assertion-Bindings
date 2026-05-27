# GiFo-RFC-0119 (V0.6)

GAuth Identity Assertion Bindings

New Request for Comments of Gimel Foundation (GiFo RFC) - GAuth Identity Assertion Bindings

Abstract of RFC: This RFC normatively defines the field-level projection from upstream identity assertions
- SAML 2.0 Assertion, OIDC ID Token, W3C Verifiable Presentation / Verifiable Credential
(including the EUDI-Wallet ARF v1.4 / v1.5 sub-profile and the SD-JWT VC + Key-Binding
JWT presentation form) - onto the GAuth synthetic identity-assertion envelope
consumed by Gimel Foundation services downstream. The envelope shape itself is
defined in RFC 0210 §6.1.1. This RFC specifies, per protocol family, which upstream
fields populate which envelope fields, which fields gate Resource-AS acceptance
without being propagated, how lifetime and freshness are truncated, how holder-of-key
binding is canonicalized and discriminated across protocol families, how replay is
detected, and how the EUDI-Wallet ARF compliance points cascade into the projection.
Three structural design principles do load-bearing work throughout:
(i) (ii) (iii) subject is always re-resolved against the local directory, never copied from
the upstream assertion, so NameID / sub / actor_object_id forgery does not
propagate;
the §4 / §5 / §6 binding tables are mirror-symmetric across protocol families,
so a downstream consumer cannot infer the upstream protocol from
envelope shape alone;
the principal_evidence.holder_of_key_thumbprint field is envelope-shape-
symmetric but not value-equivalent across protocol families even when the
underlying key material is identical, because §5.7a mTLS hashes the
certificate as presented in the TLS handshake while §4.7.3 X.509 hashes the
certificate carried in SAML <KeyInfo> and the two routinely dijer under cross-
signing, mid-validity re-issuance, or chain re-composition - cross-family
comparisons MUST discriminate via
principal_evidence.holder_of_key_binding_type.
This RFC is normative for the field-projection layer above XAA (draft-ietf-oauth-identity-
assertion-authz-grant) — bridges implementing XAA at the wire still need §4 / §5 for
envelope synthesis. Out of scope: WS-Federation (explicit-exclude target per OI-2),
Shibboleth-extensions to SAML-Core, CAS, ledger-anchored DIDs, mDoc-internal CBOR
(in-scope target for v0.6 per OI-9), and PQC novel-primitive binding constructs (in-scope
path for standard-algorithm PQC migration via §2.4 + §6.9 (e); novel-primitive constructs
deferred to a successor RFC).


You are more than welcome to contribute !

Legal Provisions for users of this page

Please see the Legal Provisions under https://gimelfoundation.com

In particular the following terms apply:

GiFo RFC 0080 Legal Provisions for the Gimel Foundation

GiFo RFC 0090 Legal Provisions Related to Gimel Foundation Documents

GiFo RCC 0100 Rights Contributors Provide to the Gimel Foundation
