# NextPerson

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md)

## Purpose

NextPerson is an independent, human-centered personal information access and integration module within the NextLife ecosystem. It provides a unified, person-centered view of information held by different institutions and services.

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
