[00m---
[00mlayout: default
[00mtitle: Strike Zone Layout Reference
[00m---
[00m
[00m[00m# Strike Zone Layout Reference

This reference describes the strike zone grid used in PitchWorks.

## Zone Overview

PitchWorks uses a 17-zone system:
- **9 strike zones** (inner grid)
- **8 ball zones** (outer perimeter)

## Strike Zone Grid (Zones 1-9)

The strike zone is divided into a 3x3 grid, numbered from the pitcher's perspective:

```
         Catcher's View

    ┌───────┬───────┬───────┐
    │       │       │       │
    │   7   │   8   │   9   │   High
    │       │       │       │
    ├───────┼───────┼───────┤
    │       │       │       │
    │   4   │   5   │   6   │   Middle
    │       │       │       │
    ├───────┼───────┼───────┤
    │       │       │       │
    │   1   │   2   │   3   │   Low
    │       │       │       │
    └───────┴───────┴───────┘
      Inside  Middle  Outside
    (RHB)             (RHB)
```

### Zone Descriptions

| Zone | Location | Description |
|------|----------|-------------|
| 1 | Low Inside | Lower-left corner (RHB inside, LHB outside) |
| 2 | Low Middle | Lower-center, belt-high down |
| 3 | Low Outside | Lower-right corner (RHB outside, LHB inside) |
| 4 | Middle Inside | Middle-left, waist-high |
| 5 | Middle Middle | Heart of the plate ("the danger zone") |
| 6 | Middle Outside | Middle-right, waist-high |
| 7 | High Inside | Upper-left corner |
| 8 | High Middle | Upper-center, chest-high |
| 9 | High Outside | Upper-right corner |

## Ball Zones (Zones 10-17)

Ball zones surround the strike zone:

```
    ┌───────┬───────────────────────┬───────┐
    │  14   │          15           │  16   │
    ├───────┼───────┬───────┬───────┼───────┤
    │       │   7   │   8   │   9   │       │
    │  13   ├───────┼───────┼───────┤  17   │
    │       │   4   │   5   │   6   │       │
    │       ├───────┼───────┼───────┤       │
    │       │   1   │   2   │   3   │       │
    ├───────┼───────┴───────┴───────┼───────┤
    │  10   │          11           │  12   │
    └───────┴───────────────────────┴───────┘
```

### Ball Zone Descriptions

| Zone | Location | Description |
|------|----------|-------------|
| 10 | Low Inside | Below and inside the zone |
| 11 | Low | Below the zone (in the dirt) |
| 12 | Low Outside | Below and outside the zone |
| 13 | Inside | Way inside (off the plate) |
| 14 | High Inside | Above and inside |
| 15 | High | Above the zone |
| 16 | High Outside | Above and outside |
| 17 | Outside | Way outside |

## Using the Zone Grid

### Recording a Pitch Location

1. After a pitch is recorded
2. Tap the corresponding zone in the grid
3. The pitch entry updates to show the selection

### Statistics by Zone

The Statistics screen shows placement charts that visualize where pitches landed:
- Darker areas indicate more pitches
- Helps identify command patterns and tendencies

## Zone-Based Statistics

PitchWorks calculates:
- **Strike %**: Pitches in zones 1-9 ÷ total pitches
- **Zone distribution**: Count per zone for heat maps
- **Ball zone breakdown**: Which areas pitchers miss to

## Strategic Considerations

### High-Value Zones (for pitchers)
- Corners (1, 3, 7, 9): Hard to hit, often result in weak contact
- Low zones (1, 2, 3): Ground ball inducing locations

### Danger Zones
- Zone 5 (middle-middle): Easiest location for batters to hit
- Middle height (4, 5, 6): Belt-high pitches get driven

### Working the Zone
- Track pitcher tendencies to identify patterns
- Use zone data to adjust pitch selection and location
