---
wiki: Freyr-Unified-RIMS
path: /Agentic SDLC/Azure DevOps — Pull Request Flow for Document Changes
url: https://dev.azure.com/FreyrDevOps/ac7f81b5-512a-4594-81eb-ac46ce826f73/_wiki/wikis/01157276-56e7-4844-8920-16c2c0fc1fd8?pagePath=%2FAgentic%20SDLC%2FAzure%20DevOps%20%E2%80%94%20Pull%20Request%20Flow%20for%20Document%20Changes
---

Azure DevOps — Pull Request Flow for Document Changes
=====================================================

> This page explains the end-to-end process of raising a Pull Request (PR) in Azure DevOps (ADO) to merge document changes (Test Plan, Test Cases, UAT Checklist, etc.) from a **feature branch** into the **main branch**, aligned to a **release cycle**.

* * *

Table of Contents
-----------------

1.  [Overview](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#1-overview)
2.  [Release Branch Strategy](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#2-release-branch-strategy)
3.  [Step 1 — Create a Feature Branch](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#3-step-1--create-a-feature-branch)
4.  [Step 2 — Add / Update Documents](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#4-step-2--add--update-documents)
5.  [Step 3 — Raise a Pull Request in ADO](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#5-step-3--raise-a-pull-request-in-ado)
6.  [Step 4 — Review Process](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#6-step-4--review-process)
7.  [Step 5 — Resolve Comments & Update Documents](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#7-step-5--resolve-comments--update-documents)
8.  [Step 6 — Branch Policy Checks](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#8-step-6--branch-policy-checks)
9.  [Step 7 — Complete the PR (Merge to Main)](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#9-step-7--complete-the-pr-merge-to-main)
10.  [Branch & File Naming Conventions](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#10-branch--file-naming-conventions)
11.  [Roles & Responsibilities](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#11-roles--responsibilities)
12.  [Quick Reference Checklist](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#12-quick-reference-checklist)

* * *

1. Overview
-----------

The diagram below shows the high-level flow of a document-change PR in ADO, scoped to a release.

    Developer                  Azure DevOps                  Reviewers
        |                           |                             |
        |-- Create feature branch ->|                             |
        |   (from release branch)   |                             |
        |-- Add/update docs ------->|                             |
        |-- Raise PR -------------->|                             |
        |   (target: main)          |-- Notify reviewers -------->|
        |                           |<-- Review comments ---------|
        |<-- Address comments ------|                             |
        |-- Push updated docs ----->|                             |
        |                           |<-- All approve -------------|
        |                           |-- Policy checks pass        |
        |                           |-- Merge to main             |
        |                           |-- Tag release version       |
        |                           |-- Delete feature branch     |
        |                           |-- Close work items          |
    

**Release branch strategy:**

    main
     ├── release/v1.0          ← stable release branch
     ├── release/v1.1          ← next release branch
     │    └── feature/update-test-docs-v1.1   ← your working branch
     └── release/v2.0          ← future release branch
    

> **Rule:** Feature branches for document changes are always created from the relevant **release branch**, and the PR targets **`main`** after release sign-off.

* * *

2. Release Branch Strategy
--------------------------

Documents in ADO are versioned and managed **per release**, not per sprint. Each release has its own set of test documents that go through the PR process before the release is signed off.

### Release lifecycle and document flow

    Release v1.1 lifecycle
    ─────────────────────────────────────────────────────────────
     Phase            | Branch                    | Documents
    ─────────────────────────────────────────────────────────────
     Planning         | release/v1.1              | Test Plan v1.1
     Test Authoring   | feature/test-docs-v1.1    | Test Cases, RTM
     UAT Preparation  | feature/uat-docs-v1.1     | UAT Checklist
     Release Sign-off | PR → main                 | All docs merged
     Post-release     | main (tagged v1.1)        | Archived docs
    ─────────────────────────────────────────────────────────────
    

### When to raise a PR

| Trigger | PR raised by | Target branch |
| --- | --- | --- |
| Test Plan finalised for a release | QA Lead | `main` |
| Test Cases completed and reviewed | QA Engineer | `main` |
| UAT Checklist ready for sign-off | Business Analyst | `main` |
| Test Summary Report after execution | QA Lead | `main` |
| RTM updated for the release | QA Engineer | `main` |

* * *

3. Step 1 — Create a Feature Branch
-----------------------------------

Create a feature branch from the **release branch** (not directly from `main`) to isolate document changes for that release. **Never commit directly to `main` or the release branch.**

### Using ADO Web UI

1.  Go to **Repos → Branches**.
2.  Click **New branch**.
3.  Set **Based on** to `release/v<version>` (e.g. `release/v1.1`).
4.  Enter the branch name following the convention below.
5.  Click **Create branch**.

### Using Git (command line)

    # Pull the latest release branch
    git checkout release/v1.1
    git pull origin release/v1.1
    
    # Create and switch to your feature branch
    git checkout -b feature/update-test-docs-v1.1
    

### Branch naming convention

| Document type | Branch name pattern | Example |
| --- | --- | --- |
| Test Plan update | `feature/update-test-plan-v<version>` | `feature/update-test-plan-v1.1` |
| Test Cases update | `feature/update-test-cases-<module>-v<version>` | `feature/update-test-cases-login-v1.1` |
| UAT Checklist | `feature/update-uat-checklist-v<version>` | `feature/update-uat-checklist-v1.1` |
| Test Summary Report | `feature/add-test-summary-v<version>` | `feature/add-test-summary-v1.1` |
| RTM update | `feature/update-rtm-v<version>` | `feature/update-rtm-v1.1` |
| Multiple docs | `feature/update-test-docs-v<version>` | `feature/update-test-docs-v1.1` |

* * *

4. Step 2 — Add / Update Documents
----------------------------------

Make all document changes on your feature branch. Documents are grouped by release version and module.

### Documents typically included in a release PR

| File | Type | Purpose | Release phase |
| --- | --- | --- | --- |
| `Test Plan - v1.1.docx` | Word Document | Overall test strategy and scope for the release | Planning |
| `Test Cases - Login - v1.1.xlsx` | Excel Sheet | Detailed test case repository for the release | Test Authoring |
| `UAT Checklist - v1.1.md` | Markdown | User acceptance testing checklist for release sign-off | UAT |
| `Test Summary Report - v1.1.docx` | Word Document | Post-execution test summary for the release | Post-execution |
| `RTM - v1.1.xlsx` | Excel Sheet | Requirement ↔ test case traceability for the release | Throughout |

### Commit your changes

    git add .
    git commit -m "docs: update test plan and test cases for login module - Release v1.1"
    git push origin feature/update-test-docs-v1.1
    

**Commit message convention:**

    docs: <short description of what changed> - Release v<version>
    
    Examples:
      docs: add test cases TC-040 to TC-052 for login module - Release v1.1
      docs: update UAT checklist section 3.2 with forgot-password criteria - Release v1.1
      docs: revise test plan scope and entry/exit criteria - Release v1.1
      docs: add test summary report after regression cycle - Release v1.1
    

* * *

5. Step 3 — Raise a Pull Request in ADO
---------------------------------------

### Steps to create the PR

1.  Go to **Repos → Pull Requests** in ADO.
2.  Click **New pull request**.
3.  Fill in the PR form:
| Field | Value |
| --- | --- |
| **Title** | `[Release v1.1] Update test plan & test cases — Login module` |
| **Source branch** | `feature/update-test-docs-v1.1` |
| **Target branch** | `main` |
| **Description** | Summary of what changed, which release it belongs to, and why (see template below) |
| **Reviewers** | QA Lead, Project Manager, Business Analyst, Release Manager |
| **Work items** | Link all ADO work items / features for the release |
| **Labels** | `documentation`, `release-v1.1`, `testing` |
| **Milestone / Tag** | `v1.1` |

### PR description template

    ## Release
    Release version: **v1.1**
    Release date: YYYY-MM-DD
    
    ## Summary
    Brief description of what documents were changed and why for this release.
    
    ## Documents changed
    - [ ] Test Plan - v1.1.docx — updated scope, entry/exit criteria, test approach
    - [ ] Test Cases - Login - v1.1.xlsx — added TC-040 to TC-052 for login module
    - [ ] UAT Checklist - v1.1.md — section 3.2 updated with acceptance criteria
    
    ## Modules / features covered
    - Login module
    - Forgot password flow
    - Session management
    
    ## Work items linked
    - # 1042 — Login module test coverage (Release v1.1)
    - # 1078 — UAT sign-off (Release v1.1)
    - # 1091 — Forgot password flow
    
    ## Release sign-off status
    - [ ] QA execution complete
    - [ ] UAT sign-off received
    - [ ] Release Manager approved for merge
    
    ## Notes for reviewers
    Any specific areas to focus on during review.
    

* * *

6. Step 4 — Review Process
--------------------------

Once the PR is raised, assigned reviewers are notified by ADO.

### Reviewer responsibilities

| Reviewer | Focus area |
| --- | --- |
| **QA Lead** | Test coverage completeness for the release, test case format, traceability against RTM |
| **Project Manager** | Alignment with release scope and linked work items / features |
| **Business Analyst** | Acceptance criteria accuracy, business logic correctness for the release |
| **Release Manager** | Overall release readiness — confirms documents are complete before sign-off |

### Review actions available in ADO

| Action | Meaning |
| --- | --- |
| **Approve** | Reviewer is satisfied — no changes needed |
| **Approve with suggestions** | Minor suggestions, not blocking the merge |
| **Wait for author** | Reviewer needs clarification before approving |
| **Reject** | Changes required before this PR can proceed |

### Leaving comments

Reviewers can comment on:
*   **Specific files** — e.g. `Test Plan - v1.1.docx`
*   **Specific lines** — e.g. line 14 of `UAT Checklist - v1.1.md`
*   **The overall PR** — general release-level feedback

> **Note:** All comments must be **resolved** before the PR can be completed (enforced by branch policy).

* * *

7. Step 5 — Resolve Comments & Update Documents
-----------------------------------------------

When reviewers request changes, the author must address all feedback before the PR can be merged.

### 1. Address each comment

*   Update the relevant document(s).
*   Reply to the reviewer's comment explaining what was changed.

### 2. Push the updated files

    git add "UAT Checklist - v1.1.md" "Test Cases - Login - v1.1.xlsx"
    git commit -m "fix: add forgot-password acceptance criteria in UAT Checklist v1.1 section 3.2"
    git push origin feature/update-test-docs-v1.1
    

### 3. Resolve the thread

*   In ADO, mark each addressed comment thread as **Resolved**.
*   Tag the reviewer to re-review if needed — e.g. `@ReleaseManager please re-review section 3.2`.

### 4. Reviewer re-approves

After the author resolves all comments, reviewers re-visit and update their vote to **Approved**.

* * *

8. Step 6 — Branch Policy Checks
--------------------------------

ADO enforces branch policies on `main` before any PR can be completed.
| Policy | Requirement | Status indicator |
| --- | --- | --- |
| Minimum reviewers | At least **4 approvals** required (QA Lead, PM, BA, Release Manager) | ✅ / ❌ |
| Comment resolution | **All threads resolved** | ✅ / ❌ |
| Required reviewers | **QA Lead** and **Release Manager** must approve | ✅ / ❌ |
| Linked work items | At least **1 release work item** linked | ✅ / ❌ |
| Build validation | Docs linting / CI pipeline passes | ✅ / ❌ |
| No active comments | No open / pending comments | ✅ / ❌ |

> The **Complete** button is only enabled when **all** policies are satisfied.

* * *

9. Step 7 — Complete the PR (Merge to Main)
-------------------------------------------

Once all policies pass, the Release Manager or PR author completes the PR.

### Completion options in ADO

| Option | Recommended setting |
| --- | --- |
| **Merge type** | Squash commit (keeps `main` history clean per release) |
| **Delete source branch** | ✅ Yes — delete `feature/update-test-docs-v1.1` after merge |
| **Complete linked work items** | ✅ Yes — auto-close linked ADO work items for this release |
| **Auto-complete** | Optional — auto-complete when all policies pass |

### What happens after merge

    main (after merge — Release v1.1)
     ├── existing commits
     ├── merge commit  ← squashed commit from PR
     │     ├── Test Plan - v1.1.docx              ✅ merged
     │     ├── Test Cases - Login - v1.1.xlsx     ✅ merged
     │     └── UAT Checklist - v1.1.md            ✅ merged
     └── tagged: v1.1  ← release tag applied to this commit
    

### Post-merge actions

*   ADO sends a **notification** to all PR participants and the release team.
*   Linked **work items** are moved to `Closed` / `Done`.
*   Release Manager applies a **Git tag** (`v1.1`) to the merge commit for traceability.
*   The full **audit trail** (comments, approvals, history) is preserved in the PR for the release record.
*   Documents in `main` tagged `v1.1` serve as the **official release baseline**.

* * *

10. Branch & File Naming Conventions
------------------------------------

### Branch names

    feature/<doc-type>-<module>-v<version>
    
    Examples:
      feature/update-test-plan-v1.1
      feature/update-test-cases-login-v1.1
      feature/update-uat-checklist-v1.1
      feature/add-test-summary-v1.1
      feature/update-rtm-v1.1
      feature/update-test-docs-v1.1       ← for multiple docs in one PR
    

### Document file names

| Document | Naming pattern | Example |
| --- | --- | --- |
| Test Plan | `Test Plan - v<version>.docx` | `Test Plan - v1.1.docx` |
| Test Cases | `Test Cases - <Module> - v<version>.xlsx` | `Test Cases - Login - v1.1.xlsx` |
| UAT Checklist | `UAT Checklist - v<version>.md` | `UAT Checklist - v1.1.md` |
| Test Summary Report | `Test Summary - <Module> - v<version>.docx` | `Test Summary - Login - v1.1.docx` |
| RTM | `RTM - v<version>.xlsx` | `RTM - v1.1.xlsx` |

### PR title format

    [Release v<version>] <Short description> — <Module>
    
    Examples:
      [Release v1.1] Update test plan and test cases — Login module
      [Release v1.1] Add UAT checklist for release sign-off
      [Release v2.0] Revise RTM and test summary — Payment module
    

### Release tag format (applied to main after merge)

    v<major>.<minor>.<patch>
    
    Examples:
      v1.0.0   ← initial release
      v1.1.0   ← minor feature release
      v1.1.1   ← patch / hotfix release
      v2.0.0   ← major release
    

* * *

11. Roles & Responsibilities
----------------------------

| Role | Responsibility |
| --- | --- |
| **QA Engineer / Author** | Create branch from the release branch, update documents, raise PR, address review comments, push changes, resolve threads |
| **QA Lead** | Review test coverage and test case quality for the release, approve or request changes |
| **Project Manager** | Verify alignment with release scope and work item linkage, approve |
| **Business Analyst** | Validate acceptance criteria and business logic accuracy for the release, approve |
| **Release Manager** | Final release readiness review, approve, apply release tag after merge, oversee post-merge actions |
| **Repository Admin** | Enforce branch policies, manage merge permissions, apply hotfix overrides if needed |

* * *

12. Quick Reference Checklist
-----------------------------

### Before raising the PR — author checklist

*   [ ] Branch created from the correct **release branch** (`release/v<version>`)
*   [ ] All document changes committed to the feature branch
*   [ ] Branch pushed to ADO remote
*   [ ] PR title includes the **release version** — e.g. `[Release v1.1]`
*   [ ] PR description filled with summary, release version, modules covered, and change list
*   [ ] Correct **release work items** linked to the PR
*   [ ] Correct reviewers assigned — QA Lead, PM, BA, Release Manager
*   [ ] Release labels added — e.g. `release-v1.1`, `documentation`

### During review — reviewer checklist

*   [ ] Documents reviewed against release scope and acceptance criteria
*   [ ] Traceability verified against RTM for the release
*   [ ] Comments added for any required changes
*   [ ] Vote set — Approved / Wait for author / Reject

### Before completing — author checklist

*   [ ] All review comments addressed and replied to
*   [ ] Updated documents pushed to the feature branch
*   [ ] All comment threads marked as **Resolved**
*   [ ] All 4 reviewers have **Approved** (QA Lead, PM, BA, Release Manager)
*   [ ] All branch policies show ✅ in ADO
*   [ ] Merge type set to **Squash commit**
*   [ ] **Delete source branch** option checked
*   [ ] **Complete linked work items** option checked

### After merge — release manager checklist

*   [ ] Git release tag applied to the merge commit — e.g. `v1.1.0`
*   [ ] Release baseline documents confirmed in `main`
*   [ ] Release team notified
*   [ ] ADO release work items moved to `Done`
*   [ ] PR link saved in the release notes / release record

* * *

_Last updated: May 2026 · Maintained by the QA & Release Team_