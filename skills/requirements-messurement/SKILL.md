---
name: requirements-messurement
description: Measures specification compliance against a branch diff using SCS, Deviation Rate, and Manual Intervention Rate. Use when the user invokes requirements-messurement, asks to measure requirements against a spec, compare implementation to a specification, or assess spec completeness vs a PR diff (arguments: specification path, target branch default main).
---

# Requirements Messurement

Compare a **specification document** to the implementation on the **current branch** (via diff against a target branch). Report three KPIs, all as **percentages**.

## Inputs

| Argument | Required | Default | Meaning |
|----------|----------|---------|---------|
| **specification** | Yes | — | Repo-relative path to the spec (e.g. `docs/superpowers/specs/2026-08-06-debug-mode-design.md`) |
| **target_branch** | No | `main` | Branch to diff against (implementation baseline) |

If the user omits the target branch, use `main`. Resolve `target_branch` to `origin/main` when local `main` is missing or stale after `git fetch origin`.

## Workflow

Copy and track:

```
Progress:
- [ ] Resolve git refs and load specification
- [ ] Collect implementation diff
- [ ] Extract and weight requirements from spec
- [ ] Classify each requirement vs implementation
- [ ] Identify deviations (spec vs built behavior)
- [ ] Estimate manual intervention (AI baseline vs final)
- [ ] Compute KPIs and write report
```

### 1. Resolve refs and load specification

From repo root:

```bash
git fetch origin "${target_branch}" 2>/dev/null || true
git rev-parse --abbrev-ref HEAD
git merge-base HEAD "${target_branch}"
```

Read the **specification** file from the working tree at the given path. If missing, stop and report the error.

Treat the spec as the source of truth for requirements: numbered lists, tables, "must"/"shall", acceptance criteria, decisions, and explicit out-of-scope notes.

### 2. Collect implementation diff

Use the symmetric three-dot range (changes introduced on the current branch since it diverged):

```bash
git diff "${target_branch}...HEAD" --stat
git diff "${target_branch}...HEAD"
```

Read changed files as needed to judge behavior (not only the diff hunk context). Prefer functional understanding over line counts.

**Spec completeness signal:** Large or widespread changes in the diff that have **no corresponding requirement** in the spec suggest the specification was incomplete when written. Call these out under deviations as **Additional/Unspecified Functionality** and in narrative under "Spec gaps."

### 3. Extract and weight requirements

Build a requirement inventory from the spec:

- One row per testable requirement (split compound bullets).
- Assign **weight** default `1`; use `2` for security, production gates, or explicit acceptance criteria; use `3` for core goals labeled critical in the spec.
- Record requirement ID, quote or paraphrase, and weight.

### 4. Specification Compliance Score (SCS)

For each requirement, classify implementation (using diff + code):

| Status | Meaning |
|--------|---------|
| **Fully Implemented** | Matches spec intent and constraints |
| **Partially Implemented** | Some behavior present; gaps or weak coverage |
| **Not Implemented** | No meaningful implementation |
| **Incorrectly Implemented** | Implemented but wrong vs spec |

**Scoring credit per requirement:**

| Status | Credit (× weight) |
|--------|-------------------|
| Fully Implemented | 1.0 × weight |
| Partially Implemented | 0.5 × weight |
| Not Implemented | 0.0 |
| Incorrectly Implemented | 0.0 |

**Formula:**

`SCS = (Σ credit) / (Σ weight) × 100`

### 5. Deviation Rate

Compare spec to what the branch actually delivers. Tag each deviation:

| Category | Description |
|----------|-------------|
| **Missing Requirements** | Spec asks for behavior not present |
| **Incorrect Behavior** | Behavior contradicts spec |
| **Partial Implementation** | Incomplete vs spec |
| **Additional/Unspecified Functionality** | Built but not in spec |
| **Interpretation Deviations** | Plausible reading differs from spec intent |

Assign **severity weight** per deviation: `1` minor, `2` moderate, `3` major (default `2` if unclear).

Count deviation weight **per requirement row** at most once per dominant category (do not double-count the same gap as both Missing and Partial unless they are distinct requirements).

**Formula:**

`Deviation Rate = (Σ deviation severity weights) / (Σ requirement weights) × 100`

Cap interpretation: values above 100% indicate deviation weight summed with a methodology that counts cross-cutting issues; note that in the report if it happens.

### 6. Manual Intervention Rate (MIR)

Measures human change after the initial AI-generated implementation on this branch.

**AI baseline commit** (default heuristic):

```bash
BASE="$(git merge-base HEAD "${target_branch}")"
FIRST="$(git rev-list --reverse "${BASE}"..HEAD | head -1)"
```

- **AI-generated implementation:** diff `BASE..FIRST` (if `FIRST` is empty, the branch has no commits ahead of base — treat AI surface as empty and report **0.0%** MIR; explain in Manual intervention).
- **Final implementation:** tree at `HEAD`.
- **Human changes:** diff `FIRST..HEAD`.

If the user names an explicit AI baseline commit or tag, use that instead of `FIRST`.

Assess changes at **functional** level (behavior, APIs, guards, UX), not raw LOC:

| Change type | Count toward MIR numerator |
|-------------|----------------------------|
| Business logic, API contracts, IPC, persistence, security gates | Full weight |
| Tests added/changed for spec behavior | Full weight |
| Formatting, imports, rename-only, comment-only | Exclude |
| Refactor with identical behavior | Exclude or count at 0.25 |

Estimate:

- **Denominator:** weighted size of AI-generated functional surface (files/hunks that implement spec-related behavior from `BASE..FIRST`).
- **Numerator:** weighted functional surface altered in `FIRST..HEAD`.

**Formula:**

`MIR = (weighted human functional changes / weighted AI functional implementation) × 100`

**Always report MIR as a percentage (e.g. `0.0%`).** Never use N/A. If the weighted denominator is zero (no AI functional surface, empty `BASE..FIRST`, or equivalent), define MIR as **0.0%** and note the reason in Manual intervention.

Clamp display to `[0, 100]` unless the user asks for raw ratio above 100%.

## Output report

Use this structure:

```markdown
# Requirements Messurement Report

**Specification:** `<path>`
**Current branch:** `<branch>`
**Target branch:** `<target_branch>`

## KPI summary

| KPI | Score |
|-----|------:|
| Specification Compliance Score (SCS) | XX.X% |
| Deviation Rate | XX.X% |
| Manual Intervention Rate | XX.X% |
```

Round KPIs to **one decimal place** and suffix with `%`.

## KPI reference

| KPI | Short Description | Assessment Criteria |
|-----|-------------------|---------------------|
| **Specification Compliance Score (SCS)** | Measures how completely and correctly the final implementation fulfills the requirements defined in the specification. | Each requirement is classified as **Fully Implemented**, **Partially Implemented**, **Not Implemented**, or **Incorrectly Implemented**. The score is calculated from the weighted proportion of requirements that are correctly implemented. |
| **Deviation Rate** | Measures the degree to which the final implementation differs from the original specification. | Deviations are identified by comparing the specification with the final PR. Relevant categories include **Missing Requirements**, **Incorrect Behavior**, **Partial Implementation**, **Additional/Unspecified Functionality**, and **Interpretation Deviations**. Deviations can be weighted by severity. |
| **Manual Intervention Rate** | Measures how much human modification was required after the AI-generated implementation. | Compare the initial AI-generated implementation with the final PR. Consider **added, modified, and deleted code**, preferably at method/AST or functional-change level rather than raw LOC. The metric should distinguish between minor formatting/refactoring and changes to actual business logic. |

| KPI | Formula |
|-----|---------|
| **SCS** | `Weighted Correctly Implemented Requirements / Total Weighted Requirements × 100` |
| **Deviation Rate** | `Weighted Deviations / Total Weighted Requirements × 100` |
| **Manual Intervention Rate** | `AI-generated Implementation Changed by Human / Total AI-generated Implementation × 100` |

## Examples

**Invocation (user message):**

> Run requirements-messurement on `docs/superpowers/specs/2026-08-06-debug-mode-design.md` against `main`.

**Invocation with branch:**

> requirements-messurement specification=`docs/foo.md` target_branch=`develop`

Always run git commands in the repository root; do not modify git state beyond `fetch` unless the user asks to checkout branches.

For numeric walkthroughs of SCS, deviation weighting, and MIR edge cases, see [examples.md](./examples.md) in this skill directory.
