# Technical Tradeoffs

- Chose SQLite because it is lightweight and sufficient for an assessment; the repository layer makes swapping to PostgreSQL straightforward.
- Used offset pagination for simplicity; cursor pagination would be preferable at much larger scales.
- Kept RBAC limited to HR and Employee to focus on core requirements.
- Aggregated analytics on demand; in production, heavy reports could be cached or precomputed.
- Need an AI assistant (natural language → SQL) to satisfy the "answer questions about how the org pays people" requirement for building a full chatbot that can be implemented later.
