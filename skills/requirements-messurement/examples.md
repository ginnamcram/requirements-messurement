# requirements-messurement — examples

## Example requirement weights

From a spec with a **Goal** section and a **Production** constraint:

| ID | Requirement | Weight |
|----|-------------|-------:|
| R1 | Debug mode only in dev builds | 3 |
| R2 | Settings toggle persisted in electron-store | 2 |
| R3 | Tool bubbles in chat when tool finishes | 2 |
| R4 | Main process console.debug for tools | 1 |

If R1–R3 are Fully Implemented and R4 is Partially Implemented:

- Credits: 3 + 2 + 2 + 0.5 = 7.5
- Total weight: 8
- **SCS = 7.5 / 8 × 100 = 93.8%**

## Example deviation

Implementation adds a user-facing "Export debug log" button not mentioned in spec:

| Category | Severity |
|----------|---------:|
| Additional/Unspecified Functionality | 2 |

If total requirement weight is 8:

- **Deviation Rate = 2 / 8 × 100 = 25.0%**

(Other deviations add their severity weights to the numerator.)

## Example MIR

- `BASE` = merge-base with `main`
- `FIRST` = first commit on feature branch (AI)
- AI diff touches settings + IPC; human diff only adjusts copy in settings UI

Numerator: small functional copy change → low weight  
Denominator: full AI feature surface → higher weight  

**MIR** might be ~15% (illustrative; agent must justify weights in the report).

## MIR when there is no AI surface

Branch equals `target_branch` (no commits ahead) or AI diff has no weighted functional changes:

- **MIR = 0.0%** (not N/A)
- Explain in the report (e.g. "no commits on branch" or "zero weighted AI implementation").
