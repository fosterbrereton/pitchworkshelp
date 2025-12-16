[00m---
[00mlayout: default
[00mtitle: Understanding At-Bats and Plate Appearances
[00m---
[00m
[00m[00m# Understanding At-Bats and Plate Appearances

This article explains how Pitchworks tracks at-bats and plate appearances, and why the distinction matters.

## Why Track At-Bats?

At-bat tracking enables:
- **Batters faced count**: How many hitters did the pitcher face?
- **Pitches per at-bat**: Efficiency measurement
- **First pitch strike %**: Critical performance metric
- **K/BB ratios**: Command indicators

## Plate Appearance vs. At-Bat

These terms are often confused but have distinct meanings.

### Plate Appearance (PA)

A plate appearance is ANY time a batter comes to the plate and the at-bat concludes. It includes every possible outcome.

### At-Bat (AB)

An at-bat is a more specific subset. Certain outcomes don't count as official at-bats:

| Outcome | Counts as PA? | Counts as AB? |
|---------|--------------|---------------|
| Single | Yes | Yes |
| Double | Yes | Yes |
| Triple | Yes | Yes |
| Home Run | Yes | Yes |
| Strikeout | Yes | Yes |
| Ground Out | Yes | Yes |
| Fly Out | Yes | Yes |
| Walk | Yes | **No** |
| Hit By Pitch | Yes | **No** |
| Sacrifice Fly | Yes | **No** |
| Sacrifice Bunt | Yes | **No** |
| Catcher Interference | Yes | **No** |

### Why the Difference Matters

Batting average uses At-Bats, not Plate Appearances:

```
Batting Average = Hits ÷ At-Bats
```

If walks counted as at-bats, a patient hitter who walks frequently would have a lower batting average despite being productive. The exclusion rewards plate discipline.

## How Pitchworks Detects At-Bats

### Automatic Detection

Pitchworks automatically marks a new at-bat when:

1. **Time Gap**: 8+ seconds between pitches (typical at-bat changeover)
2. **Completing Events**: After recording an at-bat-ending result

### At-Bat Ending Events

These outcomes automatically trigger a new at-bat:
- Walks (4 balls)
- Strikeouts (3 strikes)
- Hits (single, double, triple, home run)
- Outs (ground out, fly out, line out, pop out)
- Hit by pitch
- Errors
- Fielder's choice

### Manual Marking

You can manually mark at-bat boundaries:

1. Tap a pitch in the history
2. Toggle the "At-Bat" flag

Use this when:
- The automatic detection missed a boundary
- You're recording pitches in unusual circumstances
- You need to correct a mistake

## Visual Indicators

### Yellow Highlight
First pitch of a new at-bat appears with a yellow highlight.

### Count Reset
The ball-strike count resets to 0-0 at each new at-bat.

## First Pitch Strike Percentage

One of the most important pitching metrics.

### The Calculation

```
First Pitch Strike % = (First pitch strikes ÷ Total at-bats) × 100
```

### Why It Matters

Getting ahead in the count dramatically improves pitcher success:

| Count After 1st Pitch | Typical BA Against |
|----------------------|-------------------|
| 0-1 (Strike) | ~.170 |
| 1-0 (Ball) | ~.310 |

That's nearly double the batting average when behind 1-0 vs. ahead 0-1.

### Targets
- Youth: 50%+
- High School: 55%+
- College/Pro: 60%+

## Pitches Per At-Bat

### The Calculation

```
Pitches/AB = Total Pitches ÷ Batters Faced
```

### Interpretation

| Pitches/AB | Interpretation |
|------------|----------------|
| < 3.5 | Very efficient |
| 3.5 - 4.0 | Good |
| 4.0 - 4.5 | Average |
| > 4.5 | Working hard |

Lower is generally better for:
- Pitch count management
- Reducing fatigue
- Going deeper into games

However, pitchers with high strikeout rates often have higher pitches per at-bat (more 2-strike counts = more pitches).

## Count Tracking

### How Pitchworks Tracks the Count

The count is derived from recorded results:

- **Ball**: Zone 10-17 + "Looking"
- **Strike**: Zone 1-9 + "Looking", or "Swinging", or "Foul"

### Count Display
Shown as `B-S` (Balls-Strikes) on the main screen.

### Full Count
A 3-2 count means the next pitch ends the at-bat (walk, strikeout, or ball in play).

## Common Scenarios

### Walk
- Count reaches 4-0, 4-1, 4-2, or 3-2 with ball 4
- PA: Yes, AB: No
- New at-bat begins

### Strikeout
- Count reaches 0-3, 1-3, 2-3, or 3-2 with strike 3
- PA: Yes, AB: Yes
- New at-bat begins

### Foul with Two Strikes
- Count stays at X-2
- At-bat continues
- Still counted as a strike for strike %

### Hit By Pitch
- At-bat ends immediately
- PA: Yes, AB: No
- Count is irrelevant

## Tips for Accurate Tracking

1. **Mark zones immediately** after each pitch for accurate ball/strike tracking
2. **Use at-bat markers** if automatic detection seems wrong
3. **Review yellow highlights** to verify at-bat boundaries
4. **Watch the count display** to confirm it matches the actual game count
