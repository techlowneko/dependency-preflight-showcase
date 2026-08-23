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
