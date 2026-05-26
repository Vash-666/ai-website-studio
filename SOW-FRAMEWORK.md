# AI Website Studio - SOW Framework for Agents

**Project:** AI-Powered Website Creation Studio  
**Process:** SDLC (Software Development Life Cycle)  
**Date:** 2026-05-10  
**Status:** Framework Design

---

## 🎯 Overview

This framework defines how to spawn and coordinate agents for website creation projects following proper SDLC phases. Each phase has a dedicated SOW document that agents execute.

---

## 📋 SDLC Phases & Agent Spawning Strategy

### Phase 1: Requirements Gathering
**Lead Agent:** @product  
**Duration:** 1-2 days  
**Output:** Requirements Specification Document

```
sessions_spawn(
    agentId="product",
    task="[SOW-001] AI Website Studio - Requirements Gathering
    
    Client: [Client Name]
    Project: [Website Type - e.g., Portfolio, E-commerce, SaaS]
    
    Deliverables:
    1. User Requirements Document (URD)
    2. Functional Requirements Specification (FRS)
    3. Non-Functional Requirements (NFR)
    4. Success Criteria & KPIs
    
    Context:
    - Business goals
    - Target audience
    - Competitor analysis
    - Technical constraints
    - Budget/timeline
    
    Acceptance:
    - [ ] All requirements documented
    - [ ] Client sign-off obtained
    - [ ] Handoff to @scaffolder ready"
)
```

---

### Phase 2: System Design
**Lead Agent:** @grok + @scaffolder  
**Duration:** 2-3 days  
**Output:** Architecture & Design Documents

```
sessions_spawn(
    agentId="grok",
    task="[SOW-002] AI Website Studio - Architecture Design
    
    Input: Requirements from SOW-001
    
    Deliverables:
    1. System Architecture Diagram
    2. Tech Stack Selection (Next.js, DB, Hosting)
    3. Data Model Design
    4. API Specifications
    5. Security Architecture
    
    Constraints:
    - Scalability to 10k+ users
    - Performance: <2s load time
    - SEO-optimized
    - Mobile-first responsive
    
    Handoff: To @scaffolder for implementation"
)
```

---

### Phase 3: Implementation
**Lead Agent:** @scaffolder  
**Duration:** 5-10 days  
**Output:** Production Code

```
sessions_spawn(
    agentId="scaffolder",
    task="[SOW-003] AI Website Studio - Implementation
    
    Input: Architecture from SOW-002
    
    Deliverables:
    1. Project scaffolding (Next.js + TypeScript)
    2. Component library setup
    3. Database schema & migrations
    4. API routes implementation
    5. Frontend pages & components
    6. Authentication & authorization
    7. Testing suite (unit + integration)
    
    Quality Gates:
    - TypeScript strict mode
    - ESLint + Prettier configured
    - 80%+ test coverage
    - Build passes without errors
    
    Handoff: To @quality for QA"
)
```

---

### Phase 4: Quality Assurance
**Lead Agent:** @quality  
**Duration:** 2-3 days  
**Output:** QA Report & Bug Fixes

```
sessions_spawn(
    agentId="quality",
    task="[SOW-004] AI Website Studio - Quality Assurance
    
    Input: Implementation from SOW-003
    
    Deliverables:
    1. Code Review Report
    2. Security Audit
    3. Performance Benchmarks
    4. Accessibility Audit (WCAG 2.1)
    5. Cross-browser Testing
    6. Mobile Responsiveness Check
    7. Bug Report with Severity
    
    Acceptance Criteria:
    - 0 critical bugs
    - <5 minor bugs
    - Lighthouse score >90
    - All tests passing
    
    Handoff: Back to @scaffolder for fixes, then to @switch for deployment"
)
```

---

### Phase 5: Deployment
**Lead Agent:** @switch  
**Duration:** 1 day  
**Output:** Live Website

```
sessions_spawn(
    agentId="switch",
    task="[SOW-005] AI Website Studio - Deployment
    
    Input: QA-passed code from SOW-004
    
    Deliverables:
    1. Production build
    2. Domain & SSL configuration
    3. CI/CD pipeline setup
    4. Monitoring & alerting
    5. Backup & recovery procedures
    6. Documentation handover
    
    Deployment Steps:
    - Staging deployment
    - Smoke tests
    - Production deployment
    - DNS cutover
    - Post-deployment verification
    
    Handoff: To @content for documentation"
)
```

---

### Phase 6: Documentation & Handover
**Lead Agent:** @content  
**Duration:** 1-2 days  
**Output:** Complete Documentation

```
sessions_spawn(
    agentId="content",
    task="[SOW-006] AI Website Studio - Documentation
    
    Input: Deployed website from SOW-005
    
    Deliverables:
    1. User Manual
    2. Admin Guide
    3. API Documentation
    4. Deployment Guide
    5. Maintenance Runbook
    6. Training Materials
    
    Quality Standards:
    - Clear, jargon-free language
    - Screenshots & diagrams
    - Searchable format
    - Version controlled
    
    Final Handoff: Project complete"
)
```

---

## 🔄 Master Orchestration Pattern

### Option A: Sequential (Default)
```
@switch spawns agents one phase at a time
↓
Wait for completion + quality gate
↓
Spawn next phase agent
```

### Option B: Parallel (Complex Projects)
```
@switch spawns multiple agents simultaneously
↓
@product (requirements)
@grok (architecture) - starts after req done
@scaffolder (frontend) - parallel with backend
@scaffolder (backend) - parallel with frontend
↓
@quality (integrated testing)
```

---

## 📊 SOW Template Structure

Every SOW must include:

```markdown
# SOW-[XXX]: [Phase Name]

## Metadata
- **Project:** AI Website Studio
- **Phase:** [1-6]
- **Agent:** @[agent]
- **Duration:** [X days]
- **Dependencies:** [SOW-XXX]

## Input
[What this agent receives]

## Deliverables
- [ ] Item 1
- [ ] Item 2

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Handoff
[Next agent + SOW]

## Notes
[Special instructions]
```

---

## 🎯 Example: Complete Website Project Flow

**Client:** "I need a portfolio website for my photography business"

```
Day 1-2:  @product    → Requirements (SOW-001)
Day 3-4:  @grok       → Architecture (SOW-002)
Day 5-10: @scaffolder → Build (SOW-003)
Day 11-12: @quality   → QA (SOW-004)
Day 13:   @switch     → Deploy (SOW-005)
Day 14-15: @content   → Docs (SOW-006)

Total: 15 days
Quality Score Target: ≥9.0/10
```

---

## ✅ Quality Gates Between Phases

| From | To | Gate |
|------|-----|------|
| Requirements | Design | Client sign-off |
| Design | Implementation | Architecture review |
| Implementation | QA | Build passes, tests >80% |
| QA | Deployment | 0 critical bugs |
| Deployment | Documentation | Site live, monitoring OK |

---

## 🚀 Quick Start Command

```bash
# Start a new website project
@switch: "Start AI Website Studio project for [client] - [website type]"

@switch will:
1. Create project folder: ai-website-studio/projects/[client]-[date]
2. Spawn @product with SOW-001
3. Track progress through all phases
4. Coordinate handoffs
5. Deliver final website + docs
```

---

**Framework Status:** Ready for implementation  
**Next Step:** Test with pilot project
