<p align="center">
  <img src="https://raw.githubusercontent.com/TheVicky1/Pact_OS/main/public/brand/pact-logo.png" alt="PACT OS Monogram Logo" width="64" height="64" />
</p>

<h1 align="center">15. Contributor Guide &amp; Onboarding</h1>

<p align="center">
  <em>Complete guide for first-time and experienced open-source contributors joining PACT OS.</em>
</p>

---

## 🌱 Welcome Contributors!

**PACT OS** is an open-source **TypeScript / Next.js / React** project welcoming developers, students, designers, and technical writers of all experience levels. We maintain a **Curated Beginner Issue Factory of 360+ Issues across 9+ Catalogs** specifically structured for first-time contributors and Hacktoberfest participants.

Every merged pull request is permanently honored in our [Contributors Hall of Fame](https://github.com/TheVicky1/Pact_OS/blob/main/CONTRIBUTORS.md) (**67+ community contributors** and growing)!

👉 [**Browse Live Good First Issues**](https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [**Browse Hacktoberfest Issues**](https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3Ahacktoberfest) · [**Beginner's Walkthrough**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/CONTRIBUTING-BEGINNERS.md)

---

## ⚡ The Micro-Contribution Standard

Every issue in our beginner catalogs adheres to strict principles:

1. **Single-File Scope**: Every beginner issue is strictly bounded to **1 source file** (+ its unit test file or documentation pairing).
2. **5–30 Minute Completion**: Can be completed in one sitting with basic TypeScript / React or Markdown knowledge.
3. **Zero Production Risk**: Zero database schema migrations, zero authentication changes, and zero risk to financial states.
4. **100% Offline Local Verification**: Validated locally with `npm test` across **112 test suites** without needing cloud credentials.
5. **Fast Maintainer Reviews**: First-time contributor PRs receive priority review (target turnaround under **48 hours**).

---

## 🚀 8-Step Contributor Quick Start

1. **Pick an Issue**: Browse open [**Good First Issues**](https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
2. **Claim It**: Leave a comment (e.g., *"I'd like to work on this!"*) so a maintainer can assign it to you.
3. **Fork & Clone**: Fork `TheVicky1/Pact_OS` and clone your fork (`git clone https://github.com/<your-username>/Pact_OS.git`).
4. **Create a Branch**: `git checkout -b feat/issue-123-short-name`.
5. **Make the Change**: Implement the module/fix following the issue specification.
6. **Verify Locally**: Run `npm run lint`, `npm run typecheck`, and `npm test`.
7. **Open a Pull Request**: Push your branch and link the issue (`Closes #123`).
8. **Review & Merge**: Automated CI checks and maintainers will review and guide your PR to merge!

```mermaid
graph TD
    Find[1. Find Open Issue] --> Claim[2. Comment to Claim]
    Claim --> Fork[3. Fork & Create Branch]
    Fork --> Code[4. Implement Change]
    Code --> Test[5. Local Test: npm test]
    Test --> PR[6. Submit Pull Request]
    PR --> Merge[7. Review & Merge]
```

---

## 📂 Active Beginner Issue Catalogs

| Catalog Document | Issue Range | Focus Area | Count |
| :--- | :---: | :--- | :---: |
| [**Issues #717–#752 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_BEGINNER_ISSUES_717_752.md) | `#717–#752` | Behavioral design, health, audio & utility engines | **29 Issues** |
| [**Issues #671–#685 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_HACKTOBERFEST_ISSUES_671_685.md) | `#671–#685` | Shannon entropy, geohash, decision fatigue, secret sharing | **15 Issues** |
| [**Issues #661–#670 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_HACKTOBERFEST_ISSUES_661_670.md) | `#661–#670` | If-Then triggers, temptation bundling, breathing cycles | **10 Issues** |
| [**Issues #655–#659 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_HACKTOBERFEST_ISSUES_655_659.md) | `#655–#659` | Focus cognitive recovery, Gini inequality, Yerkes-Dodson | **5 Issues** |
| [**Issues #564–#608 Micro-Tasks**](https://github.com/TheVicky1/Pact_OS/issues?q=is%3Aissue+is%3Aopen+label%3Ahacktoberfest) | `#564–#608` | Micro-utilities, currency formatters, Luhn verification | **45 Issues** |
| [**Issues #187–#204 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_HIGH_IMPACT_ISSUES_187_204.md) | `#187–#204` | Natural language parsing, Gemini AI, iCal export, local store | **18 Issues** |
| [**Issues #166–#185 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_BEGINNER_ISSUES_166_185.md) | `#166–#185` | UI badges, modal ergonomics, timezone edge cases | **20 Issues** |
| [**Issues #140–#164 Catalog**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_BEGINNER_ISSUES_140_164.md) | `#140–#164` | Accessibility focus rings, ARIA tags, unit tests | **25 Issues** |
| [**Issues #52–#71 Master Range**](https://github.com/TheVicky1/Pact_OS/blob/main/docs/GITHUB_BEGINNER_ISSUES.md) | `#52–#71` | Core foundational beginner contributions | **20 Issues** |

---

## 📌 Canonical Foundation Issues (#52–#71)

| GitHub Issue | Type | Subsystem | Target File |
| :---: | :---: | :--- | :--- |
| [#52](https://github.com/TheVicky1/Pact_OS/issues/52) | `Docs` | Developer Guide | `docs/DEVELOPMENT.md` |
| [#53](https://github.com/TheVicky1/Pact_OS/issues/53) | `Docs` | Troubleshooting | `docs/TROUBLESHOOTING.md` |
| [#54](https://github.com/TheVicky1/Pact_OS/issues/54) | `Docs` | Proof Integrations | `docs/INTEGRATIONS.md` |
| [#55](https://github.com/TheVicky1/Pact_OS/issues/55) | `Docs` | Contributor Onboarding | `docs/CONTRIBUTING-BEGINNERS.md` |
| [#56](https://github.com/TheVicky1/Pact_OS/issues/56) | `Docs` | Git Workflow Guide | `docs/GIT_WORKFLOW.md` |
| [#57](https://github.com/TheVicky1/Pact_OS/issues/57) | `Copy` | Goals Subsystem | `src/features/goals/components/goals-view.tsx` |
| [#58](https://github.com/TheVicky1/Pact_OS/issues/58) | `Copy` | Cadence Widget | `src/features/dashboard/components/daily-cadence-widget.tsx` |
| [#59](https://github.com/TheVicky1/Pact_OS/issues/59) | `UI` | Finance Ledger | `src/features/finance/components/transaction-list.tsx` |
| [#60](https://github.com/TheVicky1/Pact_OS/issues/60) | `UI` | Habit Cards | `src/features/habits/components/streak-summary-card.tsx` |
| [#61](https://github.com/TheVicky1/Pact_OS/issues/61) | `UI` | Task Form Modal | `src/features/tasks/components/task-form-modal.tsx` |
| [#62](https://github.com/TheVicky1/Pact_OS/issues/62) | `UI` | Analytics Skeleton | `src/features/analytics/components/analytics-skeleton.tsx` |
| [#63](https://github.com/TheVicky1/Pact_OS/issues/63) | `A11y` | Shortcuts Modal | `src/components/ui/keyboard-shortcuts-modal.tsx` |
| [#64](https://github.com/TheVicky1/Pact_OS/issues/64) | `A11y` | Notification Popover | `src/components/ui/notification-popover.tsx` |
| [#65](https://github.com/TheVicky1/Pact_OS/issues/65) | `A11y` | User Profile Menu | `src/components/ui/user-profile-dropdown.tsx` |
| [#66](https://github.com/TheVicky1/Pact_OS/issues/66) | `A11y` | Active Focus Card | `src/features/dashboard/components/active-focus-card.tsx` |
| [#67](https://github.com/TheVicky1/Pact_OS/issues/67) | `JSDoc` | Money Math Engine | `src/lib/money.ts` |
| [#68](https://github.com/TheVicky1/Pact_OS/issues/68) | `JSDoc` | Timezone Engine | `src/lib/time.ts` |
| [#69](https://github.com/TheVicky1/Pact_OS/issues/69) | `Test` | Habit Streaks Test | `tests/habits-routines.test.ts` |
| [#70](https://github.com/TheVicky1/Pact_OS/issues/70) | `Test` | Weekly Review Test | `tests/weekly-review.test.ts` |
| [#71](https://github.com/TheVicky1/Pact_OS/issues/71) | `Test` | Notifications Test | `tests/notifications.test.ts` |
