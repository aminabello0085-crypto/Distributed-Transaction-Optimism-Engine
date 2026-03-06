# Distributed-Transaction-Optimism-Engine
Distributed-Transaction-Optimism-Engine is a simple Clarity-based simulation of optimistic distributed transaction handling. The design intentionally models unsafe behavior patterns to demonstrate how systems can become inconsistent when coordination is weak.

## Overview
This repository contains two independent contracts:
- `two-phase-commit-avoider`: simulates multi-target updates performed without proper two-phase commit guarantees.
- `partial-failure-ignorer`: simulates workflows that proceed even after timeouts or partial failures.

The system is intentionally minimal and educational. It focuses on state modeling, auditability, and deterministic transitions using Clarity data maps and controlled public functions.

## Project Structure
- `Clarinet.toml`: Clarinet project configuration.
- `settings/`: chain and network profile configuration files.
- `contracts/`: Clarity smart contracts.
- `tests/`: test directory scaffold created by Clarinet.
- `package.json`: project package metadata and helper scripts.

## Design Principles
- Keep contract logic explicit and readable.
- Avoid external dependencies, trait dispatch, and cross-contract calls.
- Use typed data structures and fixed error constants.
- Emit key lifecycle and audit events through immutable state writes.

## Functional Scope
- Register transaction intents and operation plans.
- Track participant readiness and execution status.
- Record timeout and recovery metadata.
- Capture inconsistency indicators for post-analysis.

## Assumptions
- Contract callers are trusted to provide coherent parameters.
- No automatic compensation is executed.
- No off-chain service guarantees are enforced by contract code.

## Security Notes
This project demonstrates anti-pattern-inspired transaction coordination concepts. It is not production-safe transaction middleware and should be treated as educational code.

## Local Development
1. Install Clarinet.
2. Initialize or open this project.
3. Run contract checks:
   - `clarinet check`
4. Add or update contracts under `contracts/`.

## Branching Model
- `main`:
  - project initialization files
  - repository documentation
- `development`:
  - contract implementation and iterative updates

## Maintenance
- Keep error codes stable for client compatibility.
- Preserve backward-compatible read-only endpoints.
- Avoid introducing hidden state mutations.
