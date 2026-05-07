# Alert Design

Alerts are only useful if a person can understand them quickly under pressure. This page is about presentation and wording, not just the backend rules.

## Severity Levels

| Severity | Visual treatment | Meaning |
| --- | --- | --- |
| `NORMAL` | Green indicator | Reading is within safe bounds |
| `WARNING` | Amber indicator | A condition is moving toward risk and should be watched |
| `CRITICAL` | Red, prominent treatment | A serious condition has been detected and needs action |

## Alert Panel Principles

- Use plain language, not raw field names
- Show the severity clearly
- Include timestamp and site or herd name
- Never leave the UI blank when there are no alerts
- Keep critical information obvious on mobile

## Persona-Specific Notes

### For Sipho

- High contrast matters
- Critical alerts should be visible without extra clicks
- Flee and breach alerts need to feel urgent, not buried

### For Dr. Sarah

- Health-related filtering matters
- Security noise should be hideable when reviewing welfare concerns

## Copy Rule

The user-facing message should explain the situation in normal language. For example, "This animal has shown very little movement and may be unwell" is useful. Dumping `accel_mag_g` values on someone and calling it clarity is not.
