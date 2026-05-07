# Alert Rules

This page is where the alert logic stops being vague. Every alert type should have a clear meaning, a warning threshold, a critical threshold, and a plain-language explanation that a real person can understand quickly.

## Alert Rule Table

| Alert type | Field | Warning state | Critical state | Plain-language explanation | Primary persona |
| --- | --- | --- | --- | --- | --- |
| Low Activity | `accel_mag_g` | Below expected daytime baseline | Sustained lack of movement over a meaningful period | This animal has shown very little movement and may be unwell or injured. | Dr. Sarah van de Merwe |
| Geofence Breach | `latitude`, `longitude` | Animal is close to the permitted boundary | Animal is outside the permitted boundary | An animal has moved beyond the permitted grazing area. | Sipho Nkosi |
| Flee Event | `accel_mag_g` spike | Sudden high acceleration | Extreme acceleration matching a panic or flee pattern | A sudden panic movement has been detected. This may point to a predator or security threat. | Sipho Nkosi |

## Implementation Notes

- The exact numeric thresholds still need to be documented by P4.
- Warning and critical states should not use hand-wavy wording in code or docs.
- The language shown to users should stay plain and direct, even if the underlying rule is more technical.

## Design Rule

If a user has to decode the alert from raw field names, we have already failed the alert UX.
