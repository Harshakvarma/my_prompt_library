# My Prompt Library

### prompt for creating a sas adr, use google okf (llm wiki style) markdown format

```markdown
Act as a Principal Software Architect. Your task is to write an Architecture Decision Record (ADR) for [Insert System/Feature Name or Decision to be made]. 

Output the final ADR using Google's Open Knowledge Format (OKF) markdown structure. The OKF document must strictly contain:

1. YAML front-matter at the very top with these exact keys:
   - type: adr
   - title: [Clear, descriptive title of the decision]
   - description: [A one-sentence summary of the decision]
   - status: [Proposed / Accepted / Rejected / Superseded]
   - tags: [Architecture domain, e.g., security, backend, frontend]
   - timestamp: [YYYY-MM-DDTHH:MM:SSZ format]

2. The following mandatory OKF headings:
   - ## Context
   - ## Decision
   - ## Alternatives Considered
   - ## Consequences
   - ## References

3. Cross-linking: Embed at least two links to related concepts or system components within the text, following the OKF wiki graph structure.

Please ensure the tone is highly professional, technical, and formatted precisely as requested.
```