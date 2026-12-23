# Risk level

Score at Understand and confirm at Pick. Give one line for each factor and a final level.
Risk adds checks; it never removes the person from a decision.

| Factor | Consider |
|---|---|
| Sensitive area | Money/payments, authentication/session, personal data, migrations/storage schema, build/release config, app startup, analytics/event contracts consumed by other teams, permissions. |
| Blast radius | Users, screens, modules, and teams affected. |
| Reversibility | Can it be turned off without a release? Mobile store releases cannot be rolled back quickly. |
| Flag guard | Can exposure be guarded and stopped without a new release? |

Output:

```
SENSITIVE   <reason>
BLAST       <reason>
REVERSIBLE  <reason>
FLAG        <reason>
RISK        Low | Medium | High — <short reason>
```

Mapping. First the level: **High** = touches money, login or session, personal data, or stored
data and migrations. **Medium** = another sensitive area, or several screens, modules or teams.
**Low** = none of these. In doubt, take the higher one. "Cannot be turned off without a release"
alone does not raise a small, Low change. Then what each level adds:

- **Low:** one code reviewer at the end of Code (`stages.md`), and standard human review.
- **Medium:** two code reviewers and code owner review; flag-guard user-visible changes.
- **High:** Deep track, pre-mortem, two code reviewers, domain-owner or two human approvals,
  and flag-guarded rollout with staged percentages.

High risk forces Deep. Medium risk cannot use Quick. These checks are minimums; a person may
require more.
