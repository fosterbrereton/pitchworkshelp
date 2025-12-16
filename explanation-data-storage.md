[00m---
[00mlayout: default
[00mtitle: Session Data and Storage
[00m---
[00m
[00m[00m# Session Data and Storage

This article explains how Pitchworks stores your data and what that means for data management.

## Data Storage Overview

Pitchworks uses a local database to store all your pitching data directly on your iOS device. This ensures:
- **Fast performance**: No network delays
- **Offline operation**: Works without internet
- **Privacy**: Your data stays on your device

## What Gets Stored

### Session Data
- Session name
- Creation and modification timestamps
- All pitcher information
- All pitch records

### Per-Pitch Information
For each recorded pitch:
- Speed (MPH)
- Timestamp
- Pitcher ID (who threw it)
- Zone (1-17)
- Pitch type (fastball, curveball, etc.)
- Swing result (looking, swinging, foul, hit, out)
- At-bat marker (first pitch of at-bat)
- Trash flag (excluded from stats)
- Additional notes/outcomes

### Historical Data
When you complete sessions, data is accumulated:
- Career totals per pitcher
- Historical speed trends
- Long-term statistics

## Automatic Saving

Pitchworks saves automatically:
- After each pitch is recorded
- When you annotate a pitch
- When settings change
- When you switch pitchers

**You never need to manually save.** Data is preserved immediately.

## Session File Format

When you export a session, Pitchworks creates a `.pitchworks` file containing:
- All session metadata
- Complete pitch history
- Pitcher roster

This file can be:
- Shared with others
- Backed up to cloud storage
- Imported to another device

## Data Portability

### Exporting
1. Settings > Share Session
2. Choose export destination
3. File is created and shared

### Importing
1. Open a .pitchworks file
2. Select "Open in Pitchworks"
3. Data loads into the app

**Note**: Importing may replace current session data.

## Backup Recommendations

### Why Back Up?
- Device loss or damage
- App reinstallation
- Accidental data clearing
- Long-term record keeping

### Backup Strategy

**After Each Session:**
1. Export the session file
2. Save to cloud storage (iCloud, Dropbox, Google Drive)
3. Use descriptive filenames with dates

**Naming Convention:**
```
YYYY-MM-DD_Event_Name.pitchworks
```

Examples:
- `2024-01-15_Game_vs_Tigers.pitchworks`
- `2024-01-16_Bullpen_Practice.pitchworks`

## Data Retention

### What Persists
- All pitches until you clear them
- Pitcher roster
- Session name and metadata
- Historical statistics

### What Doesn't Persist
- Temporary UI state

## Clearing Data

### Clear Session
- Removes all pitches from current session
- Keeps pitcher roster
- Resets to empty session
- **Cannot be undone**

### Clear App Data
- Removes EVERYTHING
- Returns app to fresh install state
- **Cannot be undone**

**Always export before clearing!**

## Storage Space

Pitchworks uses minimal storage:
- Each pitch record: ~100 bytes
- 1,000 pitches: ~100 KB
- Typical season (10,000 pitches): ~1 MB

You can track tens of thousands of pitches without storage concerns.

## Data Privacy

### On-Device Only
All data stays on your device unless you explicitly export it.

### No Cloud Sync
Pitchworks doesn't automatically upload data anywhere.

### No Account Required
No login, no tracking, no data collection.

### Your Data, Your Control
You decide when and how to share your data.

## Troubleshooting Data Issues

### Data Not Saving
1. Ensure device has available storage
2. Force close and reopen app
3. Check that pitches appear in history

### Lost Data After Update
1. Check if session file was exported
2. Look for backup in cloud storage
3. Contact support with device details

### Import Not Working
1. Verify file is .pitchworks format
2. Check file isn't corrupted
3. Try re-exporting from source

## Best Practices

1. **Export after every session** - Build a habit
2. **Use cloud storage** - Protect against device loss
3. **Name sessions clearly** - Easy to find later
4. **Review before clearing** - Confirm you have backups
5. **Check stats periodically** - Verify data is recording correctly

## Future Considerations

Your exported session files serve as a permanent record. Even if you change devices or Pitchworks updates, your historical data remains accessible through these files.
