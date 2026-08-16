# Contributing to Arbellar Smart Contract

Thank you for your interest in contributing to the Arbellar Smart Contract project.

Arbellar is a Stellar Soroban-based smart contract project focused on building secure, auditable on-chain vault and arbitrage infrastructure.

This document explains how contributors should set up their development environment, understand the project structure, create changes, write and run tests, follow security practices, work with Git, and submit contributions.

Because Arbellar involves smart contracts and financial operations, correctness, security, and auditability are more important than simply moving quickly.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Current Project Status](#current-project-status)
3. [Before You Start](#before-you-start)
4. [Repository Structure](#repository-structure)
5. [Development Prerequisites](#development-prerequisites)
6. [Development Environment Setup](#development-environment-setup)
7. [Understanding the Architecture](#understanding-the-architecture)
8. [Contract Development](#contract-development)
9. [Shared Types](#shared-types)
10. [Testing](#testing)
11. [Code Quality](#code-quality)
12. [Security Requirements](#security-requirements)
13. [Financial and Accounting Safety](#financial-and-accounting-safety)
14. [Authorization and Access Control](#authorization-and-access-control)
15. [Emergency and Risk Controls](#emergency-and-risk-controls)
16. [External Contract Interactions](#external-contract-interactions)
17. [Git Workflow](#git-workflow)
18. [Branching Strategy](#branching-strategy)
19. [Commit Guidelines](#commit-guidelines)
20. [Pull Requests](#pull-requests)
21. [Code Review](#code-review)
22. [Documentation Requirements](#documentation-requirements)
23. [Deployment Guidelines](#deployment-guidelines)
24. [Secrets and Sensitive Information](#secrets-and-sensitive-information)
25. [Security Vulnerability Reporting](#security-vulnerability-reporting)
26. [Contributor Checklist](#contributor-checklist)
27. [Final Notes](#final-notes)

---

# Project Overview

Arbellar is being developed as a Stellar Soroban-based smart contract protocol.

The Phase 1 MVP is designed around a core vault architecture with logical modules responsible for:

- Vault management
- Arbitrage execution
- Fee calculation and distribution
- Treasury management
- Protocol configuration
- Emergency controls

The protocol is intended to provide a secure foundation for on-chain vault operations and arbitrage execution.

The project documentation describes the smart contract as the enforcement layer for important protocol rules, while backend services are responsible for off-chain activities such as opportunity discovery and route calculation.

Contributors should understand this separation before introducing new functionality.

---

# Current Project Status

The repository is currently at the **Phase 1 architectural foundation stage**.

The repository currently contains:

- Project architecture
- Contract module specifications
- Shared type definitions and specifications
- Security documentation
- Testing documentation
- Deployment documentation
- Development documentation
- Rust and Soroban configuration
- CI/CD-related project structure
- Project roadmap

The smart contract implementation and comprehensive automated testing are still part of the implementation roadmap.

Do not assume that documented functionality already exists in code.

When implementing a feature, use the documentation as the specification and clearly distinguish between:

- Documented architecture
- Planned functionality
- Implemented functionality
- Experimental functionality

---

# Before You Start

Before contributing, read the project's core documentation.

Start with:

```text
README.md
QUICKSTART.md
PROJECT_STRUCTURE.md
contracts/README.md
tests/README.md
