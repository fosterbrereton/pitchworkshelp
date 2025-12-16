[00m---
[00mlayout: default
[00mtitle: How Pitchworks Calculates Statistics
[00m---
[00m
[00m[00m# How Pitchworks Calculates Statistics

This article explains the methodology behind Pitchworks' statistical calculations.

## Philosophy

Pitchworks aims to provide meaningful, actionable statistics that help pitchers and coaches improve performance. The calculations follow standard baseball conventions while adding granularity useful for pitch-by-pitch analysis.

## Real-Time vs. Historical Statistics

### Session Statistics
Calculated from pitches in the current session only. These update immediately as you record pitches.

### Historical Statistics
Accumulated across multiple sessions when available. Stored in the app's database for long-term tracking.

## How Strike Percentage is Calculated

Strike percentage is the most fundamental pitching statistic.

### The Basic Calculation

```
Strike % = (Strikes ÷ Total Pitches) × 100
```

### What Counts as a Strike?

Pitchworks counts a pitch as a strike when:

1. **Called Strike**: Zone 1-9 + "Looking" result
2. **Swinging Strike**: Any zone + "Swinging" result
3. **Foul Ball**: Any zone + "Foul" result

### What Counts as a Ball?

A pitch is counted as a ball when:

1. **Called Ball**: Zone 10-17 + "Looking" result

### Edge Cases

| Situation | Counted As |
|-----------|------------|
| Foul with 2 strikes | Strike (for strike %) |
| Hit by Pitch | Neither (removed from calculation) |
| Ball in play | Strike (was in play, hittable) |

## How Speed Statistics are Calculated

### Average Speed
Simple arithmetic mean of all recorded speeds.

```
Average = Sum of all speeds ÷ Number of pitches
```

### Min/Max Speed
The lowest and highest speeds recorded. Useful for identifying velocity range.

### Standard Deviation
Measures consistency. Calculated using the standard formula:

```
σ = √(Σ(x - μ)² ÷ n)
```

Where:
- x = individual pitch speed
- μ = average speed
- n = number of pitches

**Interpretation:**
- σ < 2 MPH = Very consistent
- σ 2-4 MPH = Normal variation
- σ > 4 MPH = Inconsistent (may indicate fatigue)

## How At-Bats are Counted

### Automatic Detection
Pitchworks automatically marks a new at-bat when:
- 8+ seconds pass between pitches
- An at-bat ending event occurs (hit, out, walk, K)

### Manual Override
You can manually mark at-bat boundaries by toggling the "At-Bat" flag on any pitch.

### Plate Appearance vs. At-Bat

Following MLB conventions:

**Plate Appearance (PA)** counts everything:
- All completed batting events

**At-Bat (AB)** excludes:
- Walks (BB)
- Hit by Pitch (HBP)
- Sacrifice Fly (SF)
- Sacrifice Bunt (SAC)
- Catcher Interference (CI)

```
AB = PA - BB - HBP - SF - SAC - CI
```

## How Zone Distribution is Calculated

### Per-Zone Count
Simply counts how many pitches landed in each of the 17 zones.

### Heat Map Generation
The placement chart normalizes zone counts to show relative density:

```
Zone Intensity = (Zone Count ÷ Max Zone Count) × 100
```

This creates a visual representation where:
- Darker = More pitches
- Lighter = Fewer pitches

## How Per-Pitch-Type Statistics Work

Statistics are calculated independently for each pitch type (fastball, curveball, etc.):

1. Filter pitches by type
2. Calculate same statistics (count, speed, strike %)
3. Display side-by-side for comparison

This enables analysis like:
- "My fastball has better command than my slider"
- "My changeup velocity has improved"
- "I throw curveballs too often with 2 strikes"

## Why Some Pitches Don't Affect Statistics

### Trashed Pitches
Pitches marked as "trash" are excluded from all calculations. They remain in the history for reference but don't affect any statistics.

### Below Minimum Speed
Pitches below the minimum speed threshold are filtered before recording. They never enter the statistics.

### Incomplete Data
Pitches missing critical information (no zone, no result) may be flagged but are still included in basic counts.

## Accuracy Considerations

### Sample Size
Statistics become more meaningful with larger sample sizes:
- 10 pitches: Very noisy, high variance
- 50 pitches: Starting to be meaningful
- 100+ pitches: Reliable for analysis

### Session Context
Remember that session statistics reflect specific conditions:
- Weather
- Fatigue level
- Competition quality
- Game situation

Historical tracking helps smooth out session-to-session variance.

## Comparing to Official Statistics

Pitchworks statistics align with standard baseball metrics but may differ slightly from official scorekeeping because:

1. **Granularity**: Pitchworks tracks every pitch; official stats focus on at-bat outcomes
2. **Zone judgment**: Pitchworks uses your zone selection; umpires make calls
3. **Context**: Pitchworks doesn't account for earned/unearned runs, inherited runners, etc.

Pitchworks is optimized for pitcher development, not official record-keeping.
