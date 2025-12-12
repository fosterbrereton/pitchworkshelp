[00m---
[00mlayout: default
[00mtitle: Swing Results and Outcomes Reference
[00m---
[00m
[00m[00m# Swing Results and Outcomes Reference

This reference describes all swing results and at-bat outcomes available in PitchWorks.

## Result Categories

### No Swing

| Result | Description | Count Effect |
|--------|-------------|--------------|
| **Looking** | Batter did not swing | Ball or strike based on zone |

"Looking" combined with zone determines the call:
- Zones 1-9 (strike zone) = Called strike
- Zones 10-17 (ball zones) = Ball

### Swings Without Contact

| Result | Description | Count Effect |
|--------|-------------|--------------|
| **Swinging** | Swing and miss | Strike |

### Foul Balls

| Result | Description | Count Effect |
|--------|-------------|--------------|
| **Foul** | Foul ball | Strike (unless 2 strikes) |

Fouls with two strikes keep the count at two strikes (except bunted fouls).

## At-Bat Ending Outcomes

### Walks

| Result | Description |
|--------|-------------|
| **Walk** | Four balls (auto-calculated from count) |
| **Intentional Walk** | Intentional base on balls |
| **Hit By Pitch** | Batter hit by the pitch |

### Strikeouts

| Result | Description |
|--------|-------------|
| **Strikeout** | Three strikes (auto-calculated) |
| **Strikeout Looking** | Called third strike |
| **Strikeout Swinging** | Swinging third strike |
| **Dropped Third Strike** | Catcher drops strike three, batter may run |

### Hits

| Result | Description | Bases |
|--------|-------------|-------|
| **Single** | One-base hit | 1B |
| **Double** | Two-base hit | 2B |
| **Triple** | Three-base hit | 3B |
| **Home Run** | Four-base hit (over fence) | HR |

### Outs

| Result | Description | Abbreviation |
|--------|-------------|--------------|
| **Ground Out** | Out on ground ball | GO |
| **Fly Out** | Out on fly ball | FO |
| **Line Out** | Out on line drive | LO |
| **Pop Out** | Out on popup | PO |
| **Double Play** | Two outs on one batted ball | DP |
| **Triple Play** | Three outs on one batted ball | TP |
| **Sacrifice Fly** | Out that advances runner, not charged as AB | SF |
| **Sacrifice Bunt** | Bunt out that advances runner | SAC |

### Errors and Miscellaneous

| Result | Description |
|--------|-------------|
| **Error** | Batter reached on fielding error |
| **Fielder's Choice** | Out made on another baserunner |
| **Catcher Interference** | Batter awarded first base |

## Special Events

These can be recorded for any pitch, not just at-bat endings:

| Event | Description |
|-------|-------------|
| **Wild Pitch** | Pitch got away from catcher |
| **Passed Ball** | Catchable pitch missed by catcher |
| **Balk** | Balk called on pitcher |
| **Bad Call** | Mark a disputed call |

## Visual Indicators

PitchWorks uses color coding for outcomes:

| Color | Meaning |
|-------|---------|
| **Green dot** | Favorable for pitcher (K, out, weak contact) |
| **Red dot** | Favorable for batter (hit, walk, HBP) |

## Abbreviations in Pitch History

The pitch history shows abbreviated outcome notation:

| Notation | Meaning |
|----------|---------|
| K | Strikeout |
| BB | Walk |
| 1B | Single |
| 2B | Double |
| 3B | Triple |
| HR | Home Run |
| GO | Ground Out |
| FO | Fly Out |
| LO | Line Out |
| PO | Pop Out |
| DP | Double Play |
| HBP | Hit By Pitch |
| E | Error |
| FC | Fielder's Choice |

## Count Display

The count shows as: `B-S` (Balls-Strikes)

Examples:
- `0-0` = First pitch
- `3-2` = Full count
- `1-2` = Pitcher ahead
- `3-1` = Hitter ahead

## Statistics Impact

Different outcomes affect various statistics:

### Affects Strike %
- Looking (in zone) = +Strike
- Swinging = +Strike
- Foul = +Strike (usually)
- Looking (out of zone) = +Ball

### Affects At-Bat Count
- All hits
- All outs (except sacrifice)
- Strikeouts
- Errors
- Fielder's choice

### Does NOT Count as At-Bat
- Walks
- Hit by pitch
- Sacrifice fly
- Sacrifice bunt
- Catcher interference
