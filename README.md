[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextPerson

## Purpose

**NextPerson is the independent NextLife module where all information relating to a person is brought together.** It is the unified, person-centered access and information hub across authorized institutions, services and modules, not merely a basic profile or directory.

## Information scope (design)

- All person-related information discoverable through authorized sources: basic profile and relationships, institutional memberships, education, employment, tasks, projects, contributions, documents, feedback and service history, and other relevant domain records. The list is extensible; no category is collected or disclosed by default.
- The person can access their own available information through one place after NextID authentication and appropriate authorization; delegated or institutional access is limited to the approved purpose and fields.
- NextPerson assembles a unified view, resolving distributed records against verified person references. Where scheduled collection or storage is needed, use approved source interfaces (including NextIntegration/NextCollect as appropriate); preserve source ownership, provenance, freshness and correction paths. Store only justified information; credentials stay with NextID, and domain records remain authoritative in their source systems.
- Support both shared multi-institution NextID and institution-owned NextID deployments; use verified issuer/tenant-scoped identifiers and mappings, not a presumed global identifier or name/email matching. Prevent cross-institution disclosure.

## Responsibility boundaries

| Module | Responsibility |
| --- | --- |
| NextID | Establish and authenticate a unique, stable person identity across the ecosystem. |
| NextRole | Define and evaluate roles, permissions and access policies associated with that identity. |
| NextPerson | Resolve authorized requests for a person's information; retrieve and combine records from connected systems. |

NextPerson is the logical query point for person-related information, not a replacement for institutional systems of record or an identity provider.

## Information access flow

1. NextID authenticates the requester and establishes their unique identity.
2. NextRole determines which information and actions the requester is authorized to access, including self-access and institutional or delegated access.
3. NextPerson receives the request and resolves the relevant person identifier to authorized source-system identifiers.
4. Source adapters retrieve information via APIs, services or other approved integration methods.
5. NextPerson returns a unified view, preserving source, timestamp, verification status and any unavailable or conflicting records.

## Design principles

- A single logical person profile does not require centralized storage of every record. Prefer federated, on-demand access; cache only when justified, permitted and appropriately protected.
- Enforce authorization per person, institution, data category and operation; do not grant blanket access merely because a person has authenticated.
- Minimize collected data; respect purpose limitations, retention, applicable law and the individual's rights. No credentials or real personal information belong in this repository.
- Provide data provenance, correction paths, transparent access history and auditable integration.
- Support new institutional adapters without changing the core person identity model.

## Status

Architecture and scope definition. No production interfaces, adapters or data storage have been implemented yet.
