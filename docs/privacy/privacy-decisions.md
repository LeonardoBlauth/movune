# Privacy decisions

This document records engineering-oriented privacy decisions for Movune product definition. It is not legal advice, legal certification or a guarantee of regulatory compliance.

## Client CPF/RG protection boundary

**Decision:** The raw CPF/RG value is persisted only through a server-side document-protection port. A data-encryption key is supplied through local environment configuration for synthetic development only; no key may enter source, migrations, fixtures, logs or generated client contracts. The stored duplicate value is a normalized, organization-scoped fingerprint, and client workspaces show the document masked by default.

**Data and purpose:** CPF/RG supports administrative client identity and same-organization duplicate review. It is not exposed in client lists or duplicate candidates.

**Privacy and security constraints:** The API derives organization, authorized unit and permission context from the authenticated identity; browser input never supplies those values as authority. Revealing a full document is an explicit authorized administrative action and must remain auditable. Production key source, access controls, rotation, retention and recovery handling remain deployment decisions and must be approved before production operation.

## Physiotherapy anamnesis and signed-copy upload

**Decision:** A Physiotherapy anamnesis may be completed by an authorized professional in Movune, printed for the client's handwritten signature and then uploaded as the signed copy in PDF format up to 10 MB. Until that upload succeeds, an anamnese completed in Movune is marked **Signature pending**. Alternatively, the client may complete and sign a blank printed form; its PDF upload creates an **External signed anamnesis** record and does not require transcription of the form's content.

**Data and purpose:** The record and signed copy can contain identifiable health information. Their sole documented product purpose is authorized Physiotherapy clinical assessment and history.

**Privacy and security constraints:** Access, upload, replacement and deletion must be enforced server-side by effective organization, clinic or unit, module and explicit clinical permission. Secretarial users have no access, and administrative permission alone does not grant access. The document must remain tenant-bound, auditable and unavailable through public or guessable links. The prototype must use fictional data and must not imply that persistent clinical-file storage already exists.

**Open implementation and legal decisions:** Malware handling, storage provider, retention, deletion propagation, backup behavior, access/export support and applicable legal review must be resolved before production storage is implemented.
