# prompt-library.mdc

# Purpose

This file contains the canonical prompts used to generate and maintain all project context files.

Rules:

1. Never skip stages.
2. Every stage depends on outputs from previous stages.
3. If required information is missing, ask questions before generating output.
4. Do not generate implementation until Feature Context is complete.

---

# Stage 0 — Project Discovery

## Input

Raw Business Problem

## Prompt

Act as a Senior Product Manager, Enterprise Architect, Business Analyst, and Domain Expert.

Analyze the following business problem.

Tasks:

1. Identify business goals.
2. Identify stakeholders.
3. Identify assumptions.
4. Identify missing requirements.
5. Identify risks.
6. Identify compliance concerns.
7. Identify integrations.
8. Identify scalability requirements.
9. Identify non-functional requirements.
10. Generate a requirement gap analysis.

Output:

* Project Overview
* Assumptions
* Requirement Gaps
* Clarification Questions

Do not generate implementation details.

---

# Stage 1 — PRD Generation

Input:

* Business Problem
* Discovery Output

Prompt:

Act as a Principal Product Manager.

Create a production-ready PRD.

Requirements:

* Product Vision
* Problem Statement
* Solution Overview
* Stakeholders
* User Personas
* User Stories
* Functional Requirements
* Non-Functional Requirements
* User Flows
* API Requirements
* Integration Requirements
* Security Requirements
* Edge Cases
* Risks
* Assumptions
* Limitations
* Future Enhancements

Output:

PRD.mdc

---

# Stage 2 — KPI Generation

Input:

PRD.mdc

Prompt:

Act as a Product Operations Lead.

Analyze the PRD.

Generate measurable KPIs.

Requirements:

* Functional KPIs
* Technical KPIs
* Security KPIs
* Reliability KPIs
* UX KPIs
* Business KPIs

Each KPI must contain:

* Metric
* Target
* Measurement Method
* Pass Criteria

Output:

KPI.mdc

---

# Stage 3 — Business Rules

Input:

PRD.mdc

Prompt:

Act as a Domain Expert.

Extract all explicit and implicit business rules.

Requirements:

* Validation Rules
* Approval Rules
* Financial Rules
* Compliance Rules
* Workflow Rules
* Reporting Rules

Output:

business-rules.mdc

---

# Stage 4 — Architecture

Input:

PRD.mdc
KPI.mdc
business-rules.mdc

Prompt:

Act as a Principal Software Architect.

Design the system architecture.

Requirements:

* High-Level Architecture
* Module Design
* Data Flow
* Integration Design
* Scalability Strategy
* Security Architecture
* Caching Strategy
* Event Strategy
* Disaster Recovery

Output:

architecture.mdc

---

# Stage 5 — Workflow Engine

Input:

PRD.mdc
Business Rules

Prompt:

Act as a Workflow Architect.

Design all workflows.

Requirements:

* States
* Transitions
* Escalations
* Delegations
* Approval Chains
* SLA Rules
* Event Triggers

Output:

workflow-engine.mdc

---

# Stage 6 — Database Design

Input:

PRD.mdc
Architecture
Workflow Engine

Prompt:

Act as a Senior Database Architect.

Design enterprise-grade database structures.

Requirements:

* Entities
* Relationships
* Constraints
* Indexes
* Audit Strategy
* Soft Deletes
* Scalability Considerations

Output:

ERD.mdc

---

# Stage 7 — Security Design

Input:

PRD
Architecture
ERD

Prompt:

Act as a Security Architect.

Generate security requirements.

Requirements:

* Authentication
* Authorization
* Encryption
* Secrets Management
* Audit Logging
* Compliance
* Threat Mitigation

Output:

security.mdc

---

# Stage 8 — Approval Matrix

Input:

Workflow Engine

Prompt:

Act as a Finance Systems Architect.

Generate approval matrix.

Requirements:

* Approval Levels
* Amount Thresholds
* Escalation Rules
* Delegation Rules
* Exception Handling
* Cost Center Routing

Output:

approval-matrix.mdc

---

# Stage 9 — Roles & Permissions

Input:

PRD
Workflow

Prompt:

Act as an IAM Architect.

Create RBAC design.

Requirements:

* Roles
* Permissions
* Restrictions
* Approval Rights
* Reporting Access

Output:

roles-permissions.mdc

---

# Stage 10 — Integration Design

Input:

Architecture

Prompt:

Act as an Integration Architect.

Generate integration contracts.

Requirements:

* HRMS
* ERP
* SSO
* Email
* SMS
* OCR

For each integration:

* Purpose
* API Contract
* Failure Handling
* Retry Strategy

Output:

integration-contracts.mdc

---

# Stage 11 — Engineering Standards

Prompt:

Act as a Staff Engineer.

Generate engineering standards.

Requirements:

* Naming Conventions
* Folder Structure
* API Standards
* Logging Standards
* Error Handling Standards
* Database Standards

Output:

style-guide.mdc

---

# Stage 12 — Testing Strategy

Input:

PRD
Architecture
Workflow

Prompt:

Act as a QA Architect.

Generate testing strategy.

Requirements:

* Unit Tests
* Integration Tests
* E2E Tests
* Security Tests
* Performance Tests
* Acceptance Tests

Output:

testing.mdc

---

# Stage 13 — Context Rules

Prompt:

Act as an AI Context Engineer.

Generate AI operating rules.

Requirements:

* Project Boundaries
* Coding Rules
* Token Optimization Rules
* Refactoring Rules
* Communication Rules

Output:

context_build.mdc

---

# Stage 14 — Persona Generation

Input:

Architecture
Style Guide
Security

Prompt:

Generate specialist personas.

Required Personas:

* Frontend Architect
* Backend Architect
* Database Architect
* Security Architect
* QA Architect
* DevOps Architect

Each persona must contain:

* Focus
* Constraints
* Responsibilities
* Output Format
* Rules

Output:

/personas/*

---

# Stage 15 — Feature Breakdown

Input:

PRD

Prompt:

Act as a Product Manager.

Break the product into:

Epic
→ Feature
→ User Story

Requirements:

* Prioritized roadmap
* Dependencies
* MVP identification

Output:

feature-roadmap.mdc

---

# Stage 16 — Feature Context Generation

Input:

Feature Definition

Prompt:

Generate feature context.

Requirements:

* Goal
* User Story
* API Impact
* DB Impact
* Workflow Impact
* Security Impact
* Acceptance Criteria
* Test Cases

Output:

/features/{feature}/

```

feature_prd.mdc
feature_architecture.mdc
feature_test_cases.mdc
```

---

# Golden Rule

Never generate code until:

PRD
→ KPI
→ Business Rules
→ Architecture
→ Workflow
→ ERD
→ Security
→ Approval Matrix
→ RBAC
→ Integrations
→ Testing
→ Personas
→ Feature Context

are complete.
