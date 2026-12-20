@AGENTS.md

# Claude

Precedence: the owner's instructions, then this file, then superpowers, then other plugins.

- Small change: do it directly, without brainstorming or a written plan. Write larger plans in
  `docs/plans/<slug>.md`.
- Work in a single thread. Use several agents only when the owner asks.
- The owner does not review code or pull requests. Merge once the checks in `AGENTS.md` pass and an agent
  review found no blocking problem. Still ask before spending money, deleting data, touching
  credentials or publishing new personal details.
- Follow the existing design. Use `frontend-design` within it, unless the owner asks for a redesign.
- Do not add the Gemini worker here: the repository is public.
- In cloud sessions `gh pr` and `gh issue` fail (no GraphQL). Use the built-in GitHub tools or
  `gh api repos/NachoCL/portfolio-2.0/...`.
