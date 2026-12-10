# Kallifon Carreira — Recruitment & HR Screening Portal

**Frontend Development · Next.js & TypeScript · Workflow Integration**

> **At a glance:** Built the frontend interfaces and backend-integrated workflows for Kallifon's internal recruitment portal, covering public job listings, authenticated candidate applications with PDF résumé upload and consent, and an HR Kanban screening board.

**Role:** Frontend Development & Backend Integration (team project)  
**Status:** Deployed in production (November 2026)  
**Stack:** React · Next.js · TypeScript · Tailwind CSS

---

## The Challenge

Recruitment relied on scattered channels to handle an inbound flow of roughly **100 résumés per day**. Two distinct audiences depended on the same process:

- **Candidates** needed a fast, mobile-friendly application experience that validated data immediately and preserved draft progress so long forms would not cause drop-offs.
- **HR** needed one centralized place to publish and close roles, inspect submitted PDF résumés, and move applicants across screening stages without scattered spreadsheets.

## The Solution

Working in integration with the team's backend, I built the frontend architecture and interactive flows across both sides of the portal:

- **Public job board:** listing views with filters and accent-/case-insensitive search (so searching `"producao"` still matches `"Produção"`).
- **Authenticated application workflow:** guided multi-step submission covering personal data with immediate validation, background and experience, controlled PDF résumé upload with explicit consent, review, and confirmation.
- **Draft preservation:** form state preserved across interactions so candidates do not lose entered fields on mobile devices.
- **HR Kanban screening panel:** unified stage-based board for filtering open positions, reviewing attached PDFs, and updating candidate stages directly against backend-enforced workflow rules.

## Engineering Contributions

My work focused on full frontend ownership and integration with the backend APIs developed by the team:

- **Clear boundary of authority:** hiring stages, vacancy publication, and closing rules remain enforced by the backend; the frontend reflects and validates against those contracts instead of inventing state.
- **Form ergonomics & validation:** structured multi-step UX with immediate field feedback (including Brazilian CPF and contact validation) and controlled file-upload checks.
- **Verification:** on 16 November 2026, **124 focused tests** passed on `main` using an in-memory PGlite database and synthetic data, covering published vacancies, authenticated PDF applications, and HR screening flows.

## Outcome

The portal is deployed and running in production on Kallifon's VPS (confirmed active in November 2026).

Operational usage metrics after launch have not been formally measured.

## Confidentiality

This case study describes a private company system at a high level. It does not disclose proprietary source code, credentials, candidate personal data, uploaded résumés, or private endpoints.

---

**Levi Roiz** · [Portfolio](https://leviroiz.dev/en/kallifon-carreira) · [GitHub](https://github.com/leviroiz) · [LinkedIn](https://www.linkedin.com/in/leviroiz/)
