# 16. The Contributor Journey

> Visual walkthrough of the complete open-source contributor experience in PACT OS.

---

## 🗺️ Visual Journey Map

```mermaid
graph TD
    Landing[1. Land on Repository] --> Guide[2. Read Contributor Guide]
    Guide --> Catalog[3. Browse Catalogs #52-#752]
    Catalog --> Claim[4. Claim Issue on GitHub]
    Claim --> Setup[5. Local Setup & Branch]
    Setup --> Edit[6. Make Micro-Contribution]
    Edit --> Validate[7. Run Local Quality Gates]
    Validate --> PR[8. Open Pull Request]
    PR --> Review[9. Automated CI & Code Review]
    Review --> Merge[10. Merged to Main & Recognized]
```

---

## 🪜 Step-by-Step Stage Breakdown

### Stage 1: Landing & Discovery
Contributors enter via the main `README.md` or GitHub Topics (`good-first-issue`, `react`, `typescript`, `nextjs`).

### Stage 2: Reading Onboarding Documentation
Contributors visit `docs/CONTRIBUTING-BEGINNERS.md` or the Wiki [[Contributing Guide|15-Contributing]] to understand micro-contribution standards.

### Stage 3: Selecting a Canonical Issue
Choose an issue from our verified issue catalogs (spanning **#52–#752**) matching your interest:
- **Documentation**: #52, #53, #54, #55, #56
- **Copy & Copywriting**: #57, #58
- **UI / Styling**: #59, #60, #61, #62
- **Accessibility (a11y)**: #63, #64, #65, #66
- **JSDoc & Code Clarity**: #67, #68
- **Testing & QA**: #69, #70, #71

### Stage 4: Claiming the Issue
Leave a short comment on the issue: *"I would like to work on this issue!"* to receive assignment.

### Stage 5: Local Environment Setup
```bash
git clone https://github.com/TheVicky1/Pact_OS.git
cd Pact_OS
npm install
npm run dev
```

### Stage 6: Branch Creation
Create a branch named after the issue number and area:
```bash
git checkout -b ui/issue-61-modal-padding
```

### Stage 7: Implementation Scope
Modify **only** the single target file specified in the issue description. Avoid touching unrelated files or protected migrations.

### Stage 8: Local Validation
Execute quality verification commands:
```bash
npm test              # 112/112 domain test suites pass
npm run lint          # 0 ESLint errors
npm run typecheck     # 0 TypeScript type errors
```

### Stage 9: Opening the Pull Request
Submit your PR using the repository PR template (`.github/PULL_REQUEST_TEMPLATE.md`). Include `Fixes #<issue-number>` in your description.

### Stage 10: Fast-Path Maintainer Review
CI automatically verifies your changes. Maintainers review and merge clean PRs within 24 hours.
