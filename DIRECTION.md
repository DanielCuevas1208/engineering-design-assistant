# Engineering Design Assistant development plan

Turn a design brief into a record of which requirements have evidence. Keep the desktop, CLI and MCP views consistent.

**Design reference** · [NASA requirements verification matrix](https://www.nasa.gov/reference/system-engineering-handbook-appendix/)

These are proposed milestones. Each stage includes a check that demonstrates the result.

## Next · Requirement history

Assign stable IDs and show a unit-aware diff between two brief revisions.

**Acceptance check** · A unit-only conversion must preserve meaning. Tightening a limit must flag dependent evidence for review.

## Then · Evidence handoff

Import an Engineer MCP result and link its method, assumptions and input revision to the relevant constraint.

**Acceptance check** · Round-trip a sample through SQLite and a portable export. Missing evidence and stale calculations must remain visibly unresolved.

[Back to the README](README.md)
