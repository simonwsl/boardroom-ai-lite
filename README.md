# Boardroom AI Lite

**Think together. Decide better.**

A beginner-friendly n8n workflow that helps aspiring small business owners assess an idea before committing their startup budget.

Built for the CodingBN Phase 1 Final Project (Track D). The workflow combines AI-generated advice with a human review step before releasing the report.

## What it does

- Collects a business name, idea, startup budget (BND) and optional details.
- Checks the proposal before sending it to Gemini.
- Generates structured finance, marketing and operations advice, identifies missing information and assigns a risk level.
- Saves the assessment as a pending report.
- Lets a reviewer approve it for advisory release or reject it.
- Displays a formatted report only after approval and handles invalid input, processing failures and repeated review attempts.

```mermaid
flowchart TD
    A[Submit business idea] --> B{Valid proposal?}
    B -- No --> C[Invalid proposal]
    B -- Yes --> D[AI assessment]
    D --> E[Save pending report]
    D -. Processing failure .-> X[Processing failed]
    E --> F[Submission confirmation and report ID]
    F -. Separate reviewer form .-> G{Eligible pending report?}
    G -- No --> H[Review unavailable]
    G -- Yes --> I{Human decision}
    I -- Approve --> J[Verify approval]
    J --> K[Display advisory report]
    I -- Reject --> L[Verify rejection]
    L --> M[Rejection confirmation]
```

The diagram is simplified. See the annotated workflow for the full error routes.

## Why Lite?

The first version used separate executive assessments and a boardroom discussion. Because this was my first n8n project, I found that version too cluttered and difficult to explain. I simplified it to one Basic LLM Chain covering the same three areas while keeping validation, report storage and human review.

Lite does not contain multiple AI agents.

## Project files

| File | Purpose |
|---|---|
| [Workflow JSON](workflows/boardroom-ai-lite-v1.0-annotated-labeled.json) | Importable n8n workflow: 21 functional nodes and eight explanatory sticky notes |
| [Project report](docs/Boardroom_AI_Lite_Submission_Report_Styled.pdf) | Design decisions, implementation, challenges, lessons and limitations |
| [Flowchart](docs/Boardroom_AI_Lite_Flowchart.pdf) | Overview of the workflow |
| [Test report](testing/Boardroom_AI_Lite_Test_Report.xlsx) | Nine documented test cases |
| [Test evidence](testing/Boardroom_AI_Lite_Test_Evidence_Updated.pdf) | Representative screenshots |

## How to run it

This is an educational project, not a hosted service. You need an n8n instance supporting Data Tables, Forms, the Basic LLM Chain and n8n User Auth for the reviewer form, and your own Gemini API credential.

1. Import the workflow JSON into n8n using **Import from File**.
2. Open **Google Gemini Chat Model**, select or create your own Gemini API credential, and choose an available Gemini model. The export retains the model selection from the original workflow, which may not be available on every account or version.
3. Create a Data Table (for example, `boardroom_lite_reports`) in the same project. Add the fields below.
4. Select that table in **Save Pending Report**, **Retrieve Pending Report**, **Approve Report** and **Reject Report**. Check the existing field mappings and filters after selecting the table.
5. Confirm that **Reviewer Approval Form** requires n8n User Auth and that only trusted reviewers can access it and the Data Table. Do not make the reviewer form or reports publicly accessible.
6. Save and test both forms with fictional data before activating/publishing the workflow.

The public JSON deliberately excludes the original credential and table references, so these must be configured after import. It has no pinned submissions and is inactive by default.

### Data Table

Create these custom columns exactly as named:

| Type | Columns |
|---|---|
| String | `business_name`, `business_summary`, `financial_advice`, `marketing_advice`, `operational_advice`, `risk_level`, `missing_information`, `recommendation`, `verdict`, `approval_status`, `reviewer_notes` |
| Number | `startup_budget` |
| Boolean | `report_released` |

n8n supplies the row ID and timestamps. The workflow initializes the approval status to `PENDING` and report release to `false`.

### Example proposal

| Field | Example |
|---|---|
| Business name | GreenDesk Studio |
| Business idea | Customized desk organizers for students and office workers |
| Startup budget | 1200 |
| Additional details | Estimated equipment BND 300, emergency reserve BND 400, selling price BND 25, material cost BND 10 per unit, fixed monthly costs BND 100. Demand is not verified. |

Submit through the Startup Proposal Form and record the displayed report ID. As a trusted reviewer, inspect the stored assessment in the Data Table, then submit the report ID, decision and notes through the Reviewer Approval Form. Review calculations, distinguish estimates from confirmed facts and flag unsupported claims.

Approval releases the advisory report to the reviewer, not an automatic message to the founder. Approval does not authorize launching the business. Rejection withholds the report. Repeated reviews of an already-decided report are blocked by the pending-status check.

## Testing

Nine documented cases passed their intended checks on the original Lite workflow.

| Test | Scenario | Result |
|---|---|---|
| LT-01 | Normal proposal, medium risk | Approved report displayed |
| LT-02 | Unverified business information | Approved with reviewer notes |
| LT-03 | High-risk proposal | Rejected; report withheld |
| LT-04 | Zero startup budget | Accepted and reviewed |
| LT-05 | Negative startup budget | Invalid proposal blocked |
| CF-L01 | Invalid AI model | Controlled failure |
| CF-L02 | Invalid risk output | Fallback route selected (component test) |
| RT-L01 | Duplicate review | Blocked; original record unchanged |
| RT-L02 | Proceed verdict | Correct route selected (component test) |

Passing these tests means the intended workflow behavior was observed, not that the AI advice was always correct. Two tests used sample output to check individual routing components. The later smoke test was separate from these nine tests.

## Limitations

- Gemini can produce incorrect calculations or unsupported assumptions; human review remains necessary.
- This is not a substitute for qualified business, financial or regulatory advice.
- Simultaneous reviewer decisions and extended outages were not fully tested.
- The original n8n Cloud trial has ended. The public export was checked for structure and private references but has not been re-imported or live-tested after sanitization. The reports and screenshots document the original tested workflow.

## Useful documentation

- [Importing and exporting n8n workflows](https://docs.n8n.io/workflows/export-import/)
- [n8n Data Tables](https://docs.n8n.io/data/data-tables/)
- [Google Gemini credentials](https://docs.n8n.io/integrations/builtin/credentials/googleai/)
- [n8n Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/)

## Development

I used ChatGPT for guidance on planning, node configuration, prompts, troubleshooting, and test planning. Gemini is the model used inside the workflow. I configured and tested the workflow in n8n and reviewed the generated example reports.
