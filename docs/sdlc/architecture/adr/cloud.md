<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because Approved stack. Provides managed PostgreSQL (RDS) in a GDPR-appropriate EU region, encryption at rest, a CDN-fronted static host for the SPA and a container service for the API, scaling comfortably from a free, modest-scale launch upward.

## Consequences

More building blocks to wire together than a single-platform PaaS, but each piece is managed and right-sized for dev and thousands of users.
<!-- sdlc:auto:end adr -->