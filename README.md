# Code0 — Pre-Execution Breaking Change Guard (Product Case Study)

Status: Active build — updating deliverables daily across discovery, prioritization, PRD, Jira stories, Figma wireframes, and product analytics.

# Overview

Code0 (CodeZero) helps developers and AI coding agents understand codebases and navigate complex repositories inside an Understand → Plan → Build workflow while keeping source code local.
This product case study explores a Pre-Execution Breaking Change Guard — an impact gate between Plan and Build that flags affected downstream repositories and proposes follow-up sub-tasks before an AI coding agent executes edits.

# Problem Statement

When a developer asks an AI coding agent to modify an API route, payload field, or shared function signature in one repository, downstream services (such as web clients or billing services) can silently break. Surfacing those cross-repo dependencies before execution reduces rework without sending source code off the developer's machine.

# Deliverables Roadmap

- [ ] 01-competitor-analysis.md — Workflow benchmark across Cursor, Kiro, Graphify, and CodeZero
- [ ] 02-user-journey-and-research.md — Multi-repo developer pain points and journey map
- [ ] 03-prioritization-and-roadmap.md — RICE scoring matrix and MoSCoW MVP scope
- [ ] 04-prd.md — Full Product Requirements Document (goals, non-goals, local-only indexing constraints, edge cases)
- [ ] 05-user-stories-and-ac.md — Jira-ready user stories with Given-When-Then acceptance criteria
- [ ] wireframes/ — 3-screen VS Code sidebar flow (Plan Risk Banner, Cross-Repo Dependency Drawer, Follow-Up Sub-Task Modal)
- [ ] 06-metrics-and-analytics.md — Event taxonomy, North Star metric, and guardrail metrics

# Planned Success & Guardrail Metrics

• North Star (Target): Pre-execution detection rate of risky cross-repo changes at the Plan stage
• Guardrail: False-positive warning dismissal rate
• Guardrail: Added plan-review latency per multi-repo task
