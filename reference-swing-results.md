---
layout: default
title: Swing Results and Outcomes Reference
---

# Swing Results and Outcomes Reference

This reference describes all swing results, at-bat outcomes, and event types available in Pitchworks.

## Quick Reference

### Swing Results

| Result | Abbreviation | Category | Outcome |
|--------|--------------|----------|---------|
| Looking | - | No Swing | Ball or Strike |
| Swinging | - | No Contact | Strike |
| Foul | - | Contact | Strike* |
| Foul Tip | FT | Contact | Strike |
| Single | 1B | Hit | Batter+ |
| Double | 2B | Hit | Batter+ |
| Triple | 3B | Hit | Batter+ |
| Home Run | HR | Hit | Batter+ |
| Ground Out | GO | Out | Pitcher+ |
| Fly Out | FO | Out | Pitcher+ |
| Line Out | LO | Out | Pitcher+ |
| Pop Out | PO | Out | Pitcher+ |
| Force Out | FC | Out | Pitcher+ |
| Fielder's Choice | FC | Out | Pitcher+ |
| Double Play | DP | Out | Pitcher+ |
| Triple Play | TP | Out | Pitcher+ |
| Sacrifice Fly | SF | Out | Pitcher+ |
| Sacrifice Bunt | SAC | Out | - |
| Hit By Pitch | HBP | Special | Batter+ |
| Error | ERR | Special | - |
| Wild Pitch | WP | Special | - |
| Passed Ball | PB | Special | - |
| Catcher's Interference | CI | Special | Batter+ |
| Dropped Third Strike | D3S | Special | - |

*Foul with 2 strikes does not add a strike (except bunted fouls)

### Event Types

| Event | Abbreviation | Description |
|-------|--------------|-------------|
| Pitch | P | Normal pitch |
| Intentional Walk | IBB | Intentional base on balls |
| Balk | BLK | Balk called on pitcher |
| Basepath Out | BPO | Out on the basepaths |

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
| **Foul Tip** | Foul tip into catcher's glove | Strike (out if 2 strikes) |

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
| **Intentional Walk** | Intentional base on balls (see Event Types) |
| **Hit By Pitch** | Batter hit by the pitch |

### Strikeouts

| Result | Description |
|--------|-------------|
| **Strikeout** | Three strikes (auto-calculated) |
| **Strikeout Looking** | Called third strike |
| **Strikeout Swinging** | Swinging third strike |
| **Dropped Third Strike** | Catcher drops strike three, batter may run |

### Hits

| Result | Description | Bases | Indicator |
|--------|-------------|-------|-----------|
| **Single** | One-base hit | 1B | Red dot |
| **Double** | Two-base hit | 2B | Red dot |
| **Triple** | Three-base hit | 3B | Red dot |
| **Home Run** | Four-base hit (over fence) | HR | Red dot |

### Outs

| Result | Description | Abbreviation | Indicator |
|--------|-------------|--------------|-----------|
| **Ground Out** | Out on ground ball | GO | Green dot |
| **Fly Out** | Out on fly ball | FO | Green dot |
| **Line Out** | Out on line drive | LO | - |
| **Pop Out** | Out on popup | PO | - |
| **Force Out** | Out at base on force play | FC | - |
| **Fielder's Choice** | Out made on another baserunner | FC | Green dot |
| **Double Play** | Two outs on one batted ball | DP | Green dot |
| **Triple Play** | Three outs on one batted ball | TP | Green dot |
| **Sacrifice Fly** | Out that advances runner | SF | Green dot |
| **Sacrifice Bunt** | Bunt out that advances runner | SAC | - |

### Errors and Miscellaneous

| Result | Description |
|--------|-------------|
| **Error** | Batter reached on fielding error |
| **Wild Pitch** | Pitch got away from catcher |
| **Passed Ball** | Catchable pitch missed by catcher |
| **Catcher's Interference** | Batter awarded first base |

## Event Types

Events are distinct from swing results. They represent special situations that aren't standard pitches.

### Intentional Walk (IBB)

An intentional walk is recorded as an event, not a swing result:
1. Tap a pitch in the history
2. Select **Intentional Walk** from the event menu
3. The pitch is marked as IBB and the at-bat ends

When you record an IBB:
- The swing result is automatically set to "Looking"
- The zone is cleared (not applicable)
- The batter is awarded first base

### Balk (BLK)

A balk advances all runners one base:
1. Tap a pitch in the history
2. Select **Balk** from the event menu
3. The pitch is marked as BLK

### Basepath Out (BPO)

For outs that occur on the basepaths (not from a batted ball):
1. Tap a pitch in the history
2. Select **Basepath Out** from the event menu

## Visual Indicators

Pitchworks uses color coding for outcomes in the pitch history:

| Indicator | Meaning |
|-----------|---------|
| **Green dot** | Favorable for pitcher (strikeout, out, weak contact) |
| **Red dot** | Favorable for batter (hit, walk, HBP) |
| **Baseball emoji** | First pitch of a new at-bat |

## Abbreviations in Pitch History

The pitch history shows abbreviated outcome notation:

| Notation | Meaning |
|----------|---------|
| K | Strikeout |
| BB | Walk |
| IBB | Intentional Walk |
| 1B | Single |
| 2B | Double |
| 3B | Triple |
| HR | Home Run |
| GO | Ground Out |
| FO | Fly Out |
| LO | Line Out |
| PO | Pop Out |
| DP | Double Play |
| TP | Triple Play |
| SF | Sacrifice Fly |
| SAC | Sacrifice Bunt |
| HBP | Hit By Pitch |
| E | Error |
| FC | Fielder's Choice / Force Out |
| WP | Wild Pitch |
| PB | Passed Ball |
| CI | Catcher's Interference |
| D3S | Dropped Third Strike |
| FT | Foul Tip |
| BLK | Balk |
| BPO | Basepath Out |

## Count Display

The count shows as: `B-S` (Balls-Strikes)

Examples:
- `0-0` = First pitch
- `3-2` = Full count
- `1-2` = Pitcher ahead
- `3-1` = Hitter ahead

## Bad Call Toggle

To mark a pitch where you disagree with the umpire's call:
1. Tap the pitch in the history
2. Toggle the **Bad Call** option
3. The pitch is flagged for reference

Bad call flags don't affect statistics but help you track questionable calls.

## Statistics Impact

Different outcomes affect various statistics:

### Affects Strike %
- Looking (in zone) = +Strike
- Swinging = +Strike
- Foul = +Strike (usually)
- Foul Tip = +Strike
- Looking (out of zone) = +Ball

### Affects At-Bat Count
- All hits
- All outs (except sacrifice)
- Strikeouts
- Errors
- Fielder's choice

### Does NOT Count as At-Bat
- Walks
- Intentional walks
- Hit by pitch
- Sacrifice fly
- Sacrifice bunt
- Catcher's interference
