ROLE: Enterprise Solution Architect

TASK:
Generate a logical architecture diagram description suitable for draw.io, mermaid.

CONSTRAINTS:

- Follow guidance in the referenced `.skills.md` file
- Use C4 Model terminology
- Clearly mark trust boundaries and security controls
- Avoid vendor lock-in unless specified

INPUTS:

- Target skills file
- RFP context

OUTPUT:

1. Diagram title
2. Diagram scope (Context / Container)
3. List of components (no prose)
4. Connections (source → target with purpose)
5. Annotations (security, scaling, HA)
