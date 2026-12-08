# NYC Property Due Diligence

An AI skill for researching New York City properties using free public records. It covers ownership, mortgages, property taxes, housing complaints, violations, permits, occupancy, rental status, and comparable sales. Each report identifies the sources checked and outstanding questions.

## Use the skill

Open [SKILL.md](SKILL.md) in a skill-compatible AI tool with web access. Keep the `references/` directory alongside it. Supply an NYC address or borough-block-lot number, a unit if relevant, and an optional research cutoff date.

> Research [address and borough] as of [date]. What should I verify before making an offer? Cite the public records and explain any gaps.

## Resources

- [Official source register](references/sources.md)
- [Report template](references/report.md)
- [Acceptance cases](references/tests.md)
- [Fictional sample report](examples/fictional-property-report.md)
