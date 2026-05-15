# Downloads Guide

Download manga chapters for offline reading in DexReader.

## Overview

DexReader allows you to download chapters from MangaDex to your local device for offline reading. Perfect for reading without internet or saving bandwidth.

---

## Downloading Chapters

### Single Chapter Download

**From Manga Detail Page:**

1. Browse to manga detail page
2. Find chapter in list
3. Click **download icon** (⬇️) next to chapter
4. Download begins immediately

**From Reader:**

1. While reading a chapter
2. Click download icon in header
3. Current chapter downloads

### Multiple Chapter Download

**Select and Download:**

1. Open manga detail page
2. Enable **selection mode**
3. Check boxes next to chapters
4. Click **"Download Selected"** button
5. All selected chapters download

**Bulk Download:**

- Hold `Shift` and click to select range
- `Ctrl+A` to select all chapters
- Useful for downloading entire volumes

### Download Entire Manga

**One-Click Download All:**

1. Open manga detail page
2. Click **"Download All"** button
3. Confirm dialog appears
4. All available chapters download sequentially

**Filtering before Download:**

- Use language filter to download specific translations
- Exclude scanlation groups if needed
- Download only specific chapter ranges

---

## Download Management

### Downloads View

Access the Downloads view to manage all downloads:

**Location:** Click Downloads (⬇️) in sidebar

**Features:**

- Active downloads with progress bars
- Completed downloads grouped by manga
- Download queue management
- Storage usage display

### Download Queue

**Parallel Downloads:**

- Up to 3 simultaneous downloads (configurable)
- Remaining chapters queued automatically
- Queue processes in order

**Priority Management:**

1. Pause active downloads
2. Reorder queue by dragging
3. Resume downloads anytime

### Download Progress

**Progress Indicators:**

- **Percentage** (e.g., 45%) - Download progress
- **Page count** (e.g., 12/24) - Pages downloaded
- **Speed** (e.g., 2.5 MB/s) - Current download speed
- **Time remaining** (e.g., 30s) - Estimated completion

**Monitoring:**

- Real-time progress updates
- Pause/resume individual downloads
- Cancel downloads in progress

---

## Storage Management

### Viewing Storage Usage

**Downloads View Dashboard:**

- Total storage used
- Storage per manga title
- Number of downloaded chapters

**Sort by Size:**

1. Go to Downloads view
2. Click "Size" column header
3. Largest downloads appear first

### Deleting Downloads

**Single Chapter Deletion:**

1. Find chapter in Downloads view
2. Click **delete icon** (🗑️)
3. Confirm deletion dialog
4. Chapter files removed (soft delete)

**Bulk Deletion:**

1. Enable selection mode
2. Select multiple chapters
3. Click "Delete Selected"
4. Confirm bulk deletion

**Delete All for Manga:**

1. Right-click manga title in Downloads
2. Select "Delete All Chapters"
3. Confirm deletion
4. All chapters for that manga removed

### Soft Delete System

DexReader uses soft delete with confirmation:

- Delete dialog appears before removal
- Shows how much storage will be freed
- Option to cancel before deletion
- Permanent removal only after confirmation

---

## Download Settings

### Parallel Downloads

Control simultaneous downloads:

**Configuration (Settings → Downloads):**

- 1 - 5 parallel downloads supported
- Default: 3 simultaneous downloads
- Higher = faster but more bandwidth usage

**Recommendations:**

- Fast connection: 5 parallel
- Medium connection: 3 parallel
- Slow connection: 1-2 parallel

### Download Location

**Default Location:**

- Windows: `%APPDATA%\DexReader\downloads`
- macOS: `~/Library/Application Support/DexReader/downloads`
- Linux: `~/.config/DexReader/downloads`

**Custom Location (Settings):**

1. Go to Settings → Downloads
2. Click "Change Download Location"
3. Select folder
4. Existing downloads remain in old location

### Image Quality

Choose quality for downloads:

| Quality | Description | Size |
|---------|-------------|------|
| **High** | Original resolution | Large |
| **Medium** | Balanced quality | Medium |
| **Low** | Compressed | Small |

**Setting Quality:**

1. Settings → Downloads
2. Select "Download Quality"
3. Choose preferred quality
4. Applies to future downloads

---

## Download Status Badges

Manga cards show download status throughout the app.

### Badge Types

**📥 Downloaded**

- Appears on manga cards in Library and Browse
- Indicates at least one chapter downloaded
- Click to view downloaded chapters

**In Progress**

- Shows during active downloads
- Animated indicator
- Click to view progress

---

## Offline Reading

Once downloaded, chapters can be read without internet.

### Reading Downloaded Chapters

**Automatic Detection:**

1. Open any downloaded chapter
2. DexReader automatically uses local files
3. No internet required
4. Instant page loading

**Offline Indicator:**

- Badge shows "Offline" in reader
- No loading delays
- Full reader functionality available

### Filtering Downloaded Titles

**In Library View:**

1. Toggle "Include Downloaded Titles"
2. ON: Shows all titles
3. OFF: Hides titles with downloads
4. Useful for planning downloads

**Advanced Search:**

```
downloaded:true
```

Shows only manga with downloaded chapters.

---

## Download Strategies

### Commute Planning

Download for travel:

1. Identify ongoing manga in Library
2. Check for new chapters
3. Download all new chapters
4. Read offline during commute

### Binge Preparation

Prepare for binge reading:

1. Find completed manga (Browse → Status: Completed)
2. Click "Download All"
3. Wait for completion
4. Read entire series offline

### Bandwidth Management

Save bandwidth with scheduling:

1. Queue many chapters
2. Set parallel downloads to 1-2
3. Download during off-peak hours
4. Pause if internet needed for other tasks

---

## Download Notifications

DexReader notifies you about download events:

### Notification Types

**Download Complete:**

- Chapter finished downloading
- Ready to read offline
- Click to open chapter

**Download Failed:**

- Network error or API issue
- Retry option available
- Error details provided

**Storage Warning:**

- Low disk space detected
- Suggests deleting old downloads
- Shows storage usage

---

## Troubleshooting

### Download Fails

**Common Causes:**

- Internet connection lost
- MangaDex API unavailable
- Insufficient storage space
- Chapter removed from MangaDex

**Solutions:**

1. Check internet connection
2. Retry download
3. Check MangaDex status page
4. Free up storage space

### Slow Downloads

**Possible Issues:**

- Slow internet connection
- Too many parallel downloads
- MangaDex server congestion
- ISP throttling

**Solutions:**

1. Reduce parallel downloads
2. Download during off-peak hours
3. Check internet speed
4. Pause other bandwidth-heavy tasks

### Missing Downloaded Chapters

**Verification Steps:**

1. Check Downloads view for chapter
2. Verify download completed (100%)
3. Check storage location
4. Try re-downloading chapter

### Storage Issues

**Low Disk Space:**

1. Go to Downloads view
2. Sort by size
3. Delete large/old downloads
4. Free up storage elsewhere on device

**Cannot Change Location:**

- Ensure write permissions
- Close app and retry
- Check disk availability
- Use default location

---

## Best Practices

### Regular Maintenance

**Weekly:**

- Review downloaded chapters
- Delete chapters you've finished
- Update download queue

**Monthly:**

- Check storage usage
- Clean up old downloads
- Verify download integrity

### Organization Tips

**Collections for Downloads:**

- Create "Downloaded" collection
- Mark manga with offline chapters
- Easy tracking of offline content

**Naming Conventions:**

- DexReader uses manga title + chapter number
- Organized in folders by title
- Easy to locate manually if needed

---

## Advanced Features

### Download Automation (Future)

Planned features:

- Auto-download new chapters for favorites
- Schedule downloads for specific times
- Smart download based on reading pace

### Compression Options (Future)

Planned settings:

- Additional compression levels
- Trade-off between quality and size
- Automatic cleanup of old downloads

---

## Next Steps

- **[Reading Manga](Reading-Manga)** - Read your downloaded chapters
- **[Library Management](Library-Management)** - Organize downloaded titles
- **[User Guide](User-Guide)** - Explore other features
