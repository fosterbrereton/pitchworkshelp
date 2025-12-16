[00m---
[00mlayout: default
[00mtitle: Statistics Reference
[00m---
[00m
[00m[00m# Statistics Reference

This reference defines all statistics calculated by Pitchworks.

## Pitch Count Statistics

### Total Pitches
Total number of pitches recorded for a pitcher (excluding trashed pitches).

### Pitches Per At-Bat
Average number of pitches thrown per at-bat.

**Formula:** `Total Pitches ÷ Batters Faced`

## Speed Statistics

### Minimum Speed (Min)
The slowest pitch recorded, in MPH.

### Maximum Speed (Max)
The fastest pitch recorded, in MPH.

### Average Speed (Avg)
The mean speed across all pitches.

**Formula:** `Sum of all speeds ÷ Number of pitches`

### Standard Deviation (Sigma/σ)
Measure of speed consistency. Lower = more consistent.

**Formula:** Standard deviation of all recorded speeds

### Interpreting Speed Stats

| Spread (Max - Min) | Interpretation |
|-------------------|----------------|
| 1-3 MPH | Very consistent |
| 4-6 MPH | Normal variation |
| 7+ MPH | May indicate fatigue or mechanical issues |

## Strike Statistics

### Strike Percentage (Strike %)
Percentage of pitches thrown for strikes.

**Formula:** `(Pitches in zones 1-9) ÷ Total Pitches × 100`

### First Pitch Strike Percentage
How often the first pitch of an at-bat is a strike.

**Formula:** `First pitch strikes ÷ Total at-bats × 100`

**Target:** 60%+ is considered good

### Called Strike Percentage
Percentage of "looking" strikes.

**Formula:** `Called strikes ÷ Total pitches × 100`

### Swinging Strike Percentage
Percentage of swings and misses.

**Formula:** `Swinging strikes ÷ Total pitches × 100`

## At-Bat Statistics

### Batters Faced
Number of complete at-bats (plate appearances that ended).

Includes: Hits, outs, walks, strikeouts, HBP, errors

### Plate Appearances (PA)
Total batters faced including incomplete at-bats.

### At-Bats (AB)
Plate appearances minus walks, HBP, sacrifices, and interference.

**Formula:** `PA - BB - HBP - SF - SAC - CI`

## Outcome Statistics

### Strikeout Rate (K%)
Percentage of at-bats ending in strikeout.

**Formula:** `Strikeouts ÷ Batters Faced × 100`

### Walk Rate (BB%)
Percentage of at-bats ending in walk.

**Formula:** `Walks ÷ Batters Faced × 100`

### K/BB Ratio
Strikeouts divided by walks. Higher is better.

**Formula:** `Strikeouts ÷ Walks`

| K/BB Ratio | Interpretation |
|------------|----------------|
| 3.0+ | Excellent |
| 2.0-3.0 | Good |
| 1.0-2.0 | Below average |
| < 1.0 | Concerning |

### Hit Rate
Percentage of at-bats resulting in hits.

**Formula:** `Hits ÷ At-Bats × 100`

### Ground Ball Rate (GB%)
Percentage of balls in play that were ground balls.

**Formula:** `Ground balls ÷ Balls in play × 100`

### Fly Ball Rate (FB%)
Percentage of balls in play that were fly balls.

**Formula:** `Fly balls ÷ Balls in play × 100`

## Per Pitch Type Statistics

For each pitch type (fastball, curveball, etc.), Pitchworks calculates:

| Statistic | Description |
|-----------|-------------|
| Count | Number of times thrown |
| Usage % | Percentage of total pitches |
| Min/Max/Avg | Speed range |
| Strike % | Command of this pitch |
| Whiff % | Swinging strikes when swung at |

## Zone Statistics

### Zone Distribution
Percentage of pitches in each of the 17 zones.

### Heart Rate
Percentage of pitches in zones 4, 5, 6 (middle of plate).

**Note:** Lower is generally better (avoiding the danger zone).

### Edge Rate
Percentage of pitches on the corners (zones 1, 3, 7, 9).

**Note:** Higher indicates good location ability.

## Historical Statistics

When historical data is available, Pitchworks shows:

### Career Totals
Accumulated stats across all sessions.

### Session Comparison
Current session vs. historical averages.

### Trend Indicators
Whether current performance is above or below historical norms.

## Statistics Glossary

| Abbreviation | Full Name |
|--------------|-----------|
| MPH | Miles Per Hour |
| K | Strikeout |
| BB | Base on Balls (Walk) |
| HBP | Hit By Pitch |
| AB | At-Bat |
| PA | Plate Appearance |
| IP | Innings Pitched |
| GO | Ground Out |
| FO | Fly Out |
| LD | Line Drive |
| PO | Pop Out |
| DP | Double Play |
| SF | Sacrifice Fly |
| SAC | Sacrifice Bunt |
| CI | Catcher Interference |
| σ | Standard Deviation (Sigma) |
