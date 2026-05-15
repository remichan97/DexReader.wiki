# Import & Export Guide

Transfer your manga library between DexReader and other manga reader applications.

## Overview

DexReader supports importing and exporting library data for:

- **Backup and restoration** - Save your library for future restoration
- **Cross-platform compatibility** - Transfer to/from Mihon, Tachiyomi, and other readers
- **Device migration** - Move your library to a new device

---

## Supported Formats

### DexReader Native Format

**File Extension:** `.dexreader-backup`

**Contains:**

- All favorited manga
- Reading progress and history
- Collections and organization
- User preferences
- Download metadata (not actual files)

**Use Case:** Full backup and restoration within DexReader

### Tachiyomi/Mihon Format

**File Extension:** `.tachibk` or `.proto.gz`

**Contains:**

- Manga library entries
- Reading progress
- Categories (maps to DexReader collections)
- Basic metadata

**Use Case:** Migration between DexReader and Tachiyomi/Mihon apps

---

## Exporting Your Library

### Export to DexReader Format

Create a complete backup of your library:

1. Go to **Settings** → **Data Management**
2. Click **"Export Library"**
3. Select **"DexReader Format"**
4. Choose save location
5. Click **"Export"**

**File Output:** `dexreader-backup-YYYY-MM-DD.dexreader-backup`

**What's Included:**

- ✅ All favorited manga
- ✅ Reading progress (chapters read, last page)
- ✅ Collections and categories
- ✅ Reading history
- ✅ User settings and preferences
- ✅ Download metadata (which chapters were downloaded)
- ❌ Actual downloaded chapter files (not included)

### Export to Tachiyomi/Mihon Format

Create a backup compatible with other manga readers:

1. Go to **Settings** → **Data Management**
2. Click **"Export Library"**
3. Select **"Tachiyomi/Mihon Format"**
4. Choose save location
5. Click **"Export"**

**File Output:** `tachiyomi-backup-YYYY-MM-DD.tachibk`

**What's Included:**

- ✅ Manga library entries (with MangaDex IDs)
- ✅ Reading progress
- ✅ Categories (DexReader collections → Tachiyomi categories)
- ✅ Basic metadata
- ⚠️ Limited to Tachiyomi-compatible features

**Limitations:**

- Some DexReader-specific features may not transfer
- Download data not included
- Reading history may have limited detail

---

## Importing Library Data

### Import from DexReader Backup

Restore a previous DexReader backup:

1. Go to **Settings** → **Data Management**
2. Click **"Import Library"**
3. Select **"DexReader Format"**
4. Choose backup file (`.dexreader-backup`)
5. Review import summary
6. Click **"Import"**

**Import Options:**

- **Merge** - Add to existing library (duplicates skipped)
- **Replace** - Clear existing and import (⚠️ destructive)

**What Happens:**

- All manga added to library
- Reading progress restored
- Collections recreated
- Settings applied (optional)
- Download metadata restored (files must be re-downloaded)

### Import from Tachiyomi/Mihon

Migrate from Tachiyomi or Mihon:

1. Export library from Tachiyomi/Mihon app
   - Tap hamburger menu → Settings → Backup
   - Create backup file
   - Transfer file to computer
2. In DexReader: Settings → Data Management
3. Click **"Import Library"**
4. Select **"Tachiyomi/Mihon Format"**
5. Choose backup file (`.tachibk` or `.proto.gz`)
6. Review compatibility report
7. Click **"Import"**

**Compatibility Notes:**

- Only MangaDex manga are imported
- Manga from other sources skipped (with list)
- Categories become DexReader collections
- Reading progress transferred
- Tracking data not imported

**Post-Import Steps:**

1. Verify manga in Library view
2. Check reading progress accuracy
3. Review and organize collections
4. Re-download chapters if needed

---

## Migration Scenarios

### From Tachiyomi/Mihon to DexReader

**Step-by-Step:**

1. **On Android Device (Tachiyomi/Mihon):**
   - Open Tachiyomi/Mihon
   - Settings → Backup → Create backup
   - Save backup file
   - Transfer to computer via USB/cloud

2. **On Computer (DexReader):**
   - Install DexReader
   - Settings → Data Management → Import Library
   - Select Tachiyomi/Mihon format
   - Choose transferred backup file
   - Review import summary
   - Click Import

3. **Post-Migration:**
   - Check library completeness
   - Update manga metadata (fetch latest covers)
   - Download chapters for offline reading
   - Configure preferences

### From DexReader to Tachiyomi/Mihon

**Step-by-Step:**

1. **On Computer (DexReader):**
   - Settings → Data Management → Export Library
   - Select Tachiyomi/Mihon format
   - Save backup file
   - Transfer to Android device

2. **On Android Device (Tachiyomi/Mihon):**
   - Copy backup file to device
   - Open Tachiyomi/Mihon
   - Settings → Backup → Restore backup
   - Select DexReader export file
   - Confirm restoration

3. **Post-Migration:**
   - Verify manga appeared
   - Check reading progress
   - Update library
   - Configure extensions (MangaDex)

### Between DexReader Installations

**Backup and Restore:**

1. **On Old Device/Installation:**
   - Export in DexReader format
   - Save to USB drive or cloud storage

2. **On New Device/Installation:**
   - Install DexReader
   - Import backup file
   - Choose "Replace" or "Merge"
   - Verify restoration

---

## Export Scheduling

### Manual Backups

**Recommended Frequency:**

- Weekly for active users
- After major library changes
- Before app updates
- Before device changes

### Backup Locations

**Recommended Storage:**

- External drive (USB, external HDD)
- Cloud storage (Dropbox, Google Drive, OneDrive)
- Network storage (NAS)
- Multiple locations for redundancy

**Naming Convention:**

```
dexreader-backup-2026-05-15.dexreader-backup
tachiyomi-export-2026-05-15.tachibk
```

### Automatic Backups (Future Feature)

Planned functionality:

- Scheduled automatic exports
- Configurable backup frequency
- Automatic cloud upload
- Backup rotation (keep last N backups)

---

## Troubleshooting

### Import Fails

**Common Causes:**

- Corrupted backup file
- Incompatible format version
- Insufficient permissions
- Database locked

**Solutions:**

1. Verify file integrity
2. Check file extension matches format
3. Close other DexReader instances
4. Try importing in safe mode
5. Use older backup if available

### Missing Manga After Import

**Possible Reasons:**

- Manga not from MangaDex (Tachiyomi imports)
- Manga deleted from MangaDex
- Import filtering applied

**Verification:**

1. Check import summary/log
2. Review skipped items list
3. Manually search for missing manga
4. Re-add to library if available

### Reading Progress Not Transferred

**Check:**

- Progress data in original backup
- Import mode (merge vs. replace)
- Manga ID matching

**Solutions:**

- Re-import with "Replace" mode
- Manually update progress
- Check export log for errors

### Large Backup Files

**Why It Happens:**

- Large library (1000+ manga)
- Extensive reading history
- Many collections

**Management:**

- Compress backup files (.zip)
- Clean up history before export
- Remove unused collections
- Split into multiple backups

---

## Data Privacy

### What's in Backup Files?

**Included:**

- Manga titles and IDs
- Reading progress (chapter/page numbers)
- Collections/categories
- Timestamps
- User preferences

**NOT Included:**

- MangaDex account credentials
- Personal identifying information
- Downloaded chapter files
- API tokens

### Sharing Backups

**Safe to Share:**

- Collection structures (as templates)
- Reading lists (for recommendations)

**NOT Safe to Share:**

- Complete personal backups
- Reading history (privacy concern)
- Preference files (may contain sensitive data)

---

## Advanced Features

### Selective Export

Export only specific parts of library:

1. Settings → Data Management → Advanced Export
2. Choose what to include:
   - ☑️ Manga library
   - ☑️ Reading progress
   - ☑️ Collections
   - ☐ Settings
   - ☐ History
3. Click Export

### Batch Import

Import multiple backup files:

1. Settings → Data Management → Batch Import
2. Select multiple files
3. Review merge conflicts
4. Choose merge strategy
5. Import all

### Export to JSON (Future)

Planned feature for data analysis:

- Human-readable format
- Use in spreadsheets
- Custom data processing
- Integration with other tools

---

## Best Practices

### Regular Backups

**Schedule:**

- Before major app updates
- Weekly for active readers
- After organizing library
- Before device changes

### Multiple Backup Copies

**3-2-1 Rule:**

- **3** copies of data
- **2** different media types
- **1** off-site copy

**Implementation:**

1. Local backup (computer)
2. External drive backup
3. Cloud storage backup

### Version Control

**Keep Multiple Versions:**

```
dexreader-backup-2026-05-01.dexreader-backup
dexreader-backup-2026-05-08.dexreader-backup
dexreader-backup-2026-05-15.dexreader-backup
```

Allows rollback if needed.

### Test Restorations

**Verify Backups Work:**

1. Create test backup
2. Import to fresh installation
3. Verify data integrity
4. Keep backup if successful

---

## Next Steps

- **[Library Management](Library-Management)** - Organize your imported library
- **[Downloads](Downloads)** - Re-download chapters after migration
- **[User Guide](User-Guide)** - Learn all features
