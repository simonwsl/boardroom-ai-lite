# Boardroom AI Lite

CodingBN Phase 1 Final Project — Track D

Think together. Decide better.

## 1. Project introduction

Boardroom AI Lite is a workflow that provides initial advice to someone who wants to start a small business. The user submits a business idea and a startup budget, and the system looks at the proposal from three areas: finance, marketing and operations. It also highlights risks and missing information.

I chose this idea because a first-time business owner may have a good idea but may not know what to check before spending money. The aim is not to make the decision for the owner. It is to help them identify questions they should answer first.

### Project objectives

- Collect business proposals through a simple form and check the input before sending it to AI.

- Generate structured advice using Gemini, including a risk level and recommendation.

- Save the result for human review, instead of releasing AI advice automatically.

- Handle invalid input, failed AI responses and repeated review attempts.

### Why I made a Lite version

I initially built a larger version of Boardroom AI with separate executive assessments and a boardroom discussion. As this was my first n8n workflow, I found the original canvas too cluttered and advanced, with too many nodes to explain easily. I decided to make a Lite version that kept the main purpose but was easier to follow, test and present.

Lite uses one language model chain to cover the three business areas. It does not simulate separate agents debating with one another. I kept the human review step because the AI can still make mistakes.

## 2. Workflow flowchart

The diagram shows the main process, from submitting an idea to approving or withholding the advisory report.

![Final Boardroom AI Lite workflow](Boardroom_AI_Lite_Flowchart.png)

*Figure 1. Final Boardroom AI Lite process. Technical error routes are not shown in this simplified diagram.*

## 3. How the workflow works

### Tools used

| Tool | Purpose |
| --- | --- |
| n8n Cloud | Forms, workflow logic, data storage and report display. |
| Google Gemini | Generates the business assessment in a Basic LLM Chain. |
| Structured Output Parser | Keeps the AI output in a consistent JSON format. |
| n8n Data Tables | Stores reports and their review status. |
| HTML and CSS | Displays the report and confirmation/error pages. |

### Main workflow steps

1. Proposal form — The user enters a business name, idea, startup budget in BND and optional additional details. The validation step rejects blank required text or a negative budget. A zero budget is allowed.

2. AI assessment — The Basic LLM Chain asks Gemini to produce a summary, financial, marketing and operational advice, missing information, risk level, recommendation and verdict.

3. Validate and save — Risk can be LOW, MEDIUM, HIGH or UNKNOWN. Verdict can be PROCEED_WITH_CAUTION or NEEDS_REVISION. A valid report is saved with PENDING status and report_released set to false. An unexpected value goes to the failure page.

4. Human review — In a separate form trigger within the same workflow, an authenticated reviewer checks the saved report, then enters its ID, selects APPROVE or REJECT and adds notes. Only a pending, unreleased report is eligible.

5. Apply the decision — The workflow saves the decision and notes, then checks the updated record. Approval displays the advisory report with reviewer notes; rejection displays a confirmation without releasing the report. Technical failures display a common Processing Failed page.

A Basic LLM Chain was sufficient here because the task is to produce one structured response, not to let an autonomous agent choose tools or carry out actions. The final layout uses 21 functional nodes and 8 sticky notes for documentation.

## 4. Testing and results

I tested the working Lite workflow using example business proposals, controlled failures and review checks. The purpose was to check whether the workflow followed the expected path and stored the correct review status, rather than to prove that every AI recommendation was correct.

| Test ID | Scenario | Observed result | Status |
| --- | --- | --- | --- |
| LT-01 | StudySpace Tutoring (BND 2,000) | MEDIUM risk. Approved and report displayed. | Pass |
| LT-02 | BloomCraft Studio (BND 1,800) | UNKNOWN risk. Approved and released with notes. | Pass |
| LT-03 | UrbanBites Kitchen (BND 800) | HIGH risk. Reviewer rejected; report not released. | Pass |
| LT-04 | ZeroStart Design (BND 0) | Zero budget accepted. Approved and released. | Pass |
| LT-05 | Negative startup budget | Invalid Proposal page; no new record. | Pass |
| CF-L01 | Invalid Gemini model | Controlled AI failure; Processing Failed page. Model restored. | Pass |
| CF-L02 | Invalid risk output | Synthetic VERY_HIGH risk routed to failure path. | Pass |
| RT-L01 | Conflicting repeat review | Previously approved report was not changed. | Pass |
| RT-L02 | Proceed verdict routing | Synthetic LOW risk and PROCEED_WITH_CAUTION took the expected Switch branch. | Pass |

All nine recorded tests passed their intended workflow checks. CF-L02 and RT-L02 were component tests using sample values, not complete live AI-to-release runs. The separate GreenDesk smoke test was not part of these nine cases.

The detailed test spreadsheet and updated screenshot evidence are kept as supporting documents. Some cases share the same display page, so the evidence pack uses representative screenshots rather than repeating every identical output.

## 5. Examples of human review

The following two tests show why I kept the human review step. Both received a NEEDS_REVISION verdict, but the reviewer made different decisions about releasing the advice.

### Example A: StudySpace Tutoring (LT-01)

This proposal estimated 40 tutoring sessions per month at BND 20 per session. The AI calculated a BND 18 contribution per session but did not clearly distinguish the monthly contribution from revenue. The reviewer checked the numbers and included the corrected explanation before approving the report.

| Item | Calculation | BND |
| --- | --- | --- |
| Remaining startup budget | 2,000 − 500 − 800 | 700 |
| Projected monthly revenue | 40 × 20 | 800 |
| Variable costs | 40 × 2 | 80 |
| Contribution | 800 − 80 | 720 |
| Illustrative operating surplus | 720 − 150 | 570 |

The BND 570 is only an estimate before any other unaccounted costs or founder labour. Report ID 2 was approved and released with reviewer notes.

### Example B: UrbanBites Kitchen (LT-03)

The AI described BND 1 per lunch box as profit margin and suggested that missing costs would likely exceed the remaining budget. The reviewer noted that the BND 1 was only the difference between selling price and ingredient cost, not confirmed profit. The actual costs for packaging, delivery and other expenses were still unknown.

| Item | Calculation | BND |
| --- | --- | --- |
| Remaining startup budget | 800 − 650 | 150 |
| Projected monthly revenue | 1,040 × 5 | 5,200 |
| Ingredient costs | 1,040 × 4 | 4,160 |
| Contribution before other expenses | 5,200 − 4,160 | 1,040 |
| Actual operating profit | Insufficient information | Unknown |

The BND 1,040 is the estimated contribution before packaging, delivery, utilities, labour and other expenses. Actual profitability could not be determined. Report ID 4 was rejected and remained unreleased.

An approved report means the advisory information can be displayed with the reviewer’s notes. It does not mean the business itself has been approved to launch.

## 6. Challenges and lessons learned

### Challenges faced

Keeping the workflow manageable. The original version had many connected nodes, which made it difficult to navigate and explain. The Lite version reduced the AI assessment to one chain and used sticky notes to label the main stages.

Getting consistent AI output. Gemini sometimes returned information in an unexpected form. The structured output parser and risk/verdict checks helped prevent unexpected values from being saved as a normal report. I also allowed UNKNOWN as a risk level because information can be incomplete.

Managing review status. The proposal form and reviewer form run as separate executions. I needed to retrieve the correct report using its ID and make sure it was still pending. A previously reviewed report should not be overwritten by another decision.

Handling failures. During testing I deliberately used an invalid model and an invalid risk value. Both helped check whether errors were handled without presenting an unfinished assessment as a successful report.

Making the output presentable. Raw JSON is useful for checking data but is not easy for a reader to understand. I used simple HTML displays with a consistent navy-and-gold theme, and included reviewer notes in the final report.

### What I learned

- A smaller workflow can still meet the main objective. More nodes do not necessarily make a project better.

- Expressions, IF and Switch nodes can be used to validate and route data without a large custom script.

- It is important to test the unsuccessful paths, not only the normal submission and approval paths.

- AI responses can sound confident even when costs or market demand are unknown. Human review is useful for checking the assumptions and correcting misleading claims.

## 7. Limitations and conclusion

### Limitations

- The system uses one AI model and does not independently verify market demand, costs or regulations. Its output depends on the information submitted.

- The workflow is an educational prototype. It does not replace professional business, financial or regulatory advice.

- The report is displayed to the reviewer after release; there is no separate automatic delivery to the founder.

- Testing used example proposals and controlled inputs. Simultaneous reviewer decisions and extended service outages were not fully tested.

### Conclusion

Boardroom AI Lite meets the main objective of turning a business idea into a structured advisory report with a human review step. The nine tests showed that the main submission, review and error routes worked as intended for the tested cases.

I decided to keep Lite as my final project because it is easier to understand and explain as my first n8n creation. The project also showed me that the AI assessment is only one part of an automation; validation, data handling and review are just as important.

### Supporting materials

The following project files provide more information about the workflow and testing:

- [Workflow export](boardroom-ai-lite-v1.0-annotated-labeled.json) — annotated workflow export.

- [Test spreadsheet](Boardroom_AI_Lite_Test_Report.xlsx) — detailed test cases and results.

- [Test evidence](TEST_EVIDENCE.md) — representative screenshots of testing (also available as Boardroom_AI_Lite_Test_Evidence_Updated.pdf).

- [Final flowchart](Boardroom_AI_Lite_Flowchart.png) — Figure 1 in this report; also available as a separate PDF.

### Use of AI during development

I used ChatGPT for guidance on planning, node configuration, prompts, troubleshooting, and test planning. Gemini is the model used inside the workflow. I configured and tested the workflow in n8n and reviewed the generated example reports.
