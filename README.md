# Dependency Preflight

**Agent-first dependency screening for npm and PyPI packages.**

Dependency Preflight is a production PreFlight Stack service designed for AI coding agents and automated development workflows.

Before adding a dependency, an agent can submit an exact package version and receive a structured `allow`, `review`, or `block` decision with supporting information.

The service is delivered as an x402 pay-per-use API and supports batch evaluation of up to 10 package versions per request.

> This repository is a public engineering case study. The production source code, decision rules, infrastructure configuration, and internal implementation are maintained privately.

## The Problem

Modern coding agents can discover and install dependencies with very little human involvement.

That creates a new decision point:

**Should this exact dependency version be added to the project?**

Answering that reliably can require checking several independent signals and interpreting them consistently.

Dependency Preflight turns that process into a single machine-readable API call intended for autonomous workflows.

## What It Does

Dependency Preflight evaluates exact npm and PyPI package versions using multiple dependency-risk signals, including:

- Package and version availability
- Known vulnerability information
- Package lifecycle information
- Declared licensing information
- Release and version signals
- Install-time package characteristics
- Evidence completeness

The result is normalized into one of three decisions:

| Decision | Meaning |
| --- | --- |
| `allow` | No configured issue was identified by the completed preflight checks. |
| `review` | Additional review is recommended before installation. |
| `block` | A configured blocking condition was identified. |

An `allow` result is not intended to represent a universal security guarantee. It means the package passed the checks performed by the current Dependency Preflight policy.

## Designed for AI Agents

Traditional package-analysis tools often return raw reports that still require a person to interpret the findings.

Dependency Preflight is designed differently.

The service returns a decision-oriented response that an autonomous agent can use directly while still providing enough supporting information for logging, auditing, or human review.

```text
Package Request
      │
      ▼
Dependency Preflight
      │
      ├── Package metadata
      ├── Vulnerability intelligence
      ├── Lifecycle signals
      └── Licensing signals
      │
      ▼
Decision Layer
      │
      ▼
ALLOW / REVIEW / BLOCK

```
The detailed policy logic, signal weighting, precedence rules, thresholds, and internal evidence-processing implementation are intentionally not published.

## API

### Endpoint

```text
POST https://api.preflightstack.com/v1/dependency-preflight
```

### Example Request

```json
{
  "ecosystem": "npm",
  "packages": [
    {
      "name": "lodash",
      "version": "4.17.21"
    }
  ],
  "policy": "balanced"
}
```

Requests may contain between 1 and 10 exact package versions from a single supported ecosystem.

### Simplified Response

```json
{
  "request_id": "req_example",
  "decision": "allow",
  "summary": {
    "package_count": 1,
    "allow": 1,
    "review": 0,
    "block": 0
  },
  "packages": [
    {
      "ecosystem": "npm",
      "name": "lodash",
      "requested_version": "4.17.21",
      "decision": "allow"
    }
  ]
}
```

The production response contains additional findings, evidence, lifecycle information, and explicit limitations.

## Public API Contract

| Property | Current behavior |
| --- | --- |
| Method | `POST` |
| Ecosystems | `npm`, `pypi` |
| Versions | Exact versions |
| Batch size | Up to 10 packages |
| Decisions | `allow`, `review`, `block` |
| Payment | x402 |
| Price | `$0.02` per request |

## Engineering Goals

Dependency Preflight was built around several design goals:

**Machine-readable decisions**

The API is designed for software agents rather than requiring a human to interpret a security report.

**Deterministic behavior**

The decision layer is rules-based so results remain predictable under the same policy and evidence.

**Conservative uncertainty handling**

Incomplete information is surfaced rather than silently interpreted as approval.

**Evidence-backed results**

Decisions include supporting information so callers can understand why additional review or blocking may be appropriate.

**Composable infrastructure**

The service is designed to function as a small decision primitive that other agents and automated workflows can call when needed.

## Technology

The production system is built using technologies including:

`TypeScript` `Node.js` `REST APIs` `Docker` `x402` `OpenAPI` `GitHub Actions`

It integrates external package and vulnerability information while maintaining a separate deterministic decision layer.

Production credentials, operational configuration, decision-policy implementation, internal analytics, infrastructure details, and proprietary source code are not included in this repository.

## Scope

Dependency Preflight is intended to provide an additional decision layer before dependency installation.

It is not presented as:

- A universal malware detection system
- A complete software supply-chain security platform
- A replacement for dependency scanning throughout the entire development lifecycle
- A legal opinion regarding software licensing
- A guarantee that a package is safe

The service is deliberately focused on providing a fast pre-installation decision for autonomous development workflows.

## Production Status

Dependency Preflight is a deployed PreFlight Stack service and is available through its public API and agent marketplace listing.

**PreFlight Stack:**  
https://preflightstack.com

**API Documentation:**  
https://api.preflightstack.com/docs

**Agentic Market:**  
https://agentic.market/services/api-preflightstack-com

## About This Repository

This repository documents the public behavior, purpose, and engineering approach behind Dependency Preflight.

The production implementation remains private.

The goal of this case study is to demonstrate the design and deployment of a real agent-facing API without publishing the proprietary decision engine or the implementation details required to reproduce the service.
