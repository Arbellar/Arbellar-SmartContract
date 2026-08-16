# Contributing to Arbellar Smart Contract

Thank you for your interest in contributing to the Arbellar Smart Contract project.

Arbellar is a Stellar Soroban-based smart contract project focused on secure, auditable on-chain vault and arbitrage functionality.

This document explains how to set up the development environment, work with the repository, make changes, test your work, and submit contributions.

---

## Table of Contents

- [Project Status](#project-status)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Development Environment Setup](#development-environment-setup)
- [Development Workflow](#development-workflow)
- [Working on Contracts](#working-on-contracts)
- [Code Quality](#code-quality)
- [Testing](#testing)
- [Security Requirements](#security-requirements)
- [Git Workflow](#git-workflow)
- [Commit Guidelines](#commit-guidelines)
- [Pull Requests](#pull-requests)
- [Code Review](#code-review)
- [Documentation](#documentation)
- [Deployment Guidelines](#deployment-guidelines)
- [Handling Secrets](#handling-secrets)
- [Reporting Security Vulnerabilities](#reporting-security-vulnerabilities)
- [Contributor Checklist](#contributor-checklist)

---

# Project Status

The repository is currently at the **Phase 1 architectural foundation** stage.

The current repository contains:

- Project architecture and documentation
- Soroban/Rust configuration
- Contract module specifications
- Security documentation
- Testing documentation
- CI/CD configuration
- Deployment documentation
- Development roadmap

The following are still pending implementation:

- Smart contract implementation
- Automated test suite
- Testnet deployment
- Security audit
- Public beta
- Mainnet deployment

Contributors should understand that the repository is still moving from architectural documentation into implementation.

---

# Repository Structure

The main repository structure is:

```text
Arbellar-SmartContract/
│
├── .github/
│   └── workflows/
│
├── ci/
│
├── build/
│
├── contracts/
│   ├── vault/
│   ├── execution/
│   ├── fees/
│   ├── treasury/
│   ├── config/
│   └── emergency/
│
├── packages/
│   ├── types/
│   └── test-utils/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── security/
│   └── e2e/
│
├── scripts/
│
├── deployments/
│   ├── testnet/
│   └── mainnet/
│
├── docs/
│   ├── architecture/
│   ├── contracts/
│   ├── security/
│   ├── invariants/
│   ├── integration/
│   ├── deployment/
│   └── roadmap/
│
├── Cargo.toml
├── rust-toolchain.toml
├── README.md
├── PROJECT_STRUCTURE.md
├── QUICKSTART.md
├── CONTRIBUTING.md
└── LICENSE
