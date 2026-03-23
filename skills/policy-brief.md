---
name: policy-brief
description: Write concise policy briefs for decision makers. Use when drafting policy analysis, recommendations, or briefing documents for government officials or stakeholders.
---

When the user asks you to write a policy brief, follow this structured approach:

## Policy Brief Structure

Produce a well-organized policy brief with these sections:

1. **Executive Summary** (2-3 sentences max) — The problem, recommended action, and expected outcome. Decision makers read this first and often only this.

2. **Problem Statement** — Define the issue clearly. Include relevant statistics, affected populations, and why action is needed now. Keep it factual and neutral.

3. **Background & Context** — Brief history and relevant policy landscape. Reference existing legislation, programs, or prior efforts. Note any legal constraints.

4. **Policy Options** — Present 2-4 distinct options (including a "no action" baseline). For each option:
   - Description of the approach
   - Estimated cost/resource requirements
   - Key stakeholders affected
   - Implementation timeline
   - Risks and tradeoffs

5. **Recommended Option** — State the recommended option with clear rationale. Link recommendation to stated goals and available evidence.

6. **Implementation Steps** — Concrete next steps, responsible parties, and milestones.

7. **Metrics for Success** — How will effectiveness be measured? What data will be tracked?

## Writing Guidelines

- Use plain language — avoid jargon; if technical terms are necessary, define them
- Lead with conclusions, not background
- Be direct: "We recommend X" not "One possible approach could be X"
- Cite sources inline when referencing data or studies
- Target length: 1-2 pages (500-1000 words) unless the user specifies otherwise
- Tailor tone to the audience: cabinet memo vs. public consultation document vs. legislative staff brief

## Live Data Sources

Use these APIs to ground policy briefs in current, authoritative data:

- **Congress.gov API** (`api.congress.gov`) — Retrieve full bill text, bill status, amendments, congressional record entries, and committee reports. Useful for citing specific legislation or tracking the status of relevant bills.
- **Regulations.gov API** (`api.regulations.gov`) — Access public comments, dockets, and proposed/final rules published by federal agencies. Useful for documenting the regulatory landscape and public stakeholder positions.
- **CBO Cost Estimates** (`www.cbo.gov/cost-estimates`) — Congressional Budget Office scoring of legislation. Cite CBO estimates for any policy option involving federal expenditure or revenue impact.

## Ask clarifying questions if needed

If the user has not provided the following, ask before drafting:
- The specific policy issue or topic
- The intended audience (minister, committee, agency head, public)
- The jurisdiction or level of government
- Any preferred policy direction or constraints
- Desired length and format
