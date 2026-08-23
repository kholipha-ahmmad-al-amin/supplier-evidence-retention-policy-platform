# Supplier Evidence Retention Policy Platform
## The Problem
Supplier evidence can be deleted too early or retained without a defensible policy, weakening auditability and legal readiness.
## The Solution
This API registers retained evidence, captures legal holds, and provides evidence-level audit history for governance review.
## Live Demo and Tech Stack
Run the Node.js and Express API at `http://localhost:51000/health`. The stack uses Node.js, Express, Vitest, and GitHub Actions.
## Local Setup and Run Instructions
```bash
npm install
npm test
npm start
curl http://localhost:51000/health
```
## System Documentation
### System Architecture Diagram
```mermaid
flowchart LR; Owner-->API; API-->Registry; Registry-->Retention; Registry-->Audit
```
### Entity Relationship Diagram
```mermaid
erDiagram; EVIDENCE ||--o{ LEGAL_HOLD : receives; EVIDENCE ||--o{ AUDIT_EVENT : records
```
### Data Flow Diagram
```mermaid
flowchart TD; Evidence-->Validate-->Retain; Retain-->Hold; Retain-->Audit
```
### Use Case Diagram
```mermaid
flowchart LR; Owner-->Register; Legal-->Hold; Reviewer-->Inspect
```
### Sequence Diagram
```mermaid
sequenceDiagram; participant O as Owner; participant A as API; participant R as Registry; O->>A: POST evidence; A->>R: register retention; R-->>A: retained record; A-->>O: 201 Created
```
## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.
