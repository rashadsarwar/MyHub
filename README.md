# MyHub

A unified workforce / HR-operations platform built as **two applications**:

- **MyHub.Api** - modular-monolith backend (ASP.NET Core, one deployable host, clean module boundaries inside)
- **MyHub.Web** - Angular + Metronic single-page application

## Vision

Consolidate what used to be nine separate applications into one coherent platform where
the **engine layer is 100% dynamic and front-end controlled**:

- Dynamic workflow engine: sequential, parallel, quorum, notify-only, and mixed processes with dynamic approver resolution
- Dynamic organization structure: unit types, tree, managers with history, function-type assignments
- Three-layer authorization: feature permissions + per-user action grants (Approve / Reject / Delete / Cancel / Review) + data scopes
- Dynamic menus and access, rendered per user from backend metadata

while the **product layer is crafted**: special dashboards, special pages, and business
forms are purpose-built with real UX care.

> Configure the platform, craft the product.

## Documentation

The single source of truth for scope, architecture, and the phase-by-phase build plan:

- [docs/MyHub-Master-Plan.md](docs/MyHub-Master-Plan.md)

## Status

Phase 0 (Foundation & golden path) - not started yet. See the progress tracker at the
bottom of the master plan.
