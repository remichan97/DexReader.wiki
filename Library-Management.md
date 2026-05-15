# Library Management Guide

Organize and manage your personal manga collection in DexReader.

## Overview

Your Library is your personal hub for all favorited manga. It provides tools to organize, search, and track your reading progress.

---

## Adding Manga to Library

### Method 1: From Browse

1. Search for manga in Browse view
2. Click on manga card to open detail page
3. Click the **heart icon** (♥) in the header
4. Manga is added to your Library

### Method 2: From Manga Detail

When viewing any manga detail page:

- Click **heart icon** to add/remove from favorites
- Icon fills when added (♥)
- Icon outlined when not favorited (♡)

---

## Library Views

### Favorites

Main collection of all bookmarked manga:

- Grid layout with manga cards
- Shows cover art, title, and metadata
- Status badges (downloaded, favorite)
- Latest chapter info

### Collections

Organize manga into custom groups:

**Creating Collections:**

1. Click "Create Collection" button
2. Enter collection name
3. Optionally add description
4. Click "Create"

**Adding Manga to Collections:**

1. Open manga detail page
2. Click "Add to Collection" button
3. Select one or more collections
4. Click "Save"

**Use Case Examples:**

- "Currently Reading"
- "Want to Read"
- "Completed"
- "On Hold"
- "Re-read Later"
- Genre-specific (e.g., "Isekai", "Romance")

---

## Advanced Search Syntax

Library includes powerful search capabilities with special filter syntax.

### Basic Usage

Type in the search bar using this format:

```
[query] filter1:value1 filter2:value2
```

### Available Filters

#### Status Filter

```
status:reading
status:completed
status:on-hold
status:dropped
status:plan-to-read
```

**Example:**

```
status:reading
```

Shows only manga you're currently reading.

#### Tag Filter

```
tag:action
tag:romance
tag:isekai
```

**Multiple Tags:**

```
tag:action tag:fantasy
```

#### Author Filter

```
author:"Oda Eiichiro"
author:Isayama
```

Use quotes for multi-word names:

```
author:"Koyoharu Gotouge"
```

#### Artist Filter

```
artist:"Takeshi Obata"
```

Same quoting rules as author.

#### Year Filter

**Specific year:**

```
year:2023
```

**Year range:**

```
year:2020-2023
```

#### Downloaded Filter

```
downloaded:true   # Has downloaded chapters
downloaded:false  # No downloaded chapters
```

### Combining Filters

Combine multiple filters for precise searches:

**Example 1: Current Ongoing Reads**

```
status:reading downloaded:true
```

**Example 2: Action from 2020s**

```
tag:action year:2020-2024
```

**Example 3: Specific Author's Works**

```
author:"Hajime Isayama" status:completed
```

**Example 4: Downloaded Romance**

```
tag:romance downloaded:true
```

### Filter Operators

**Exact match (default):**

```
status:reading
```

**Partial text match:**

```
title:"one piece"
```

**Combine with free text:**

```
naruto status:reading
```

Matches title "naruto" AND status "reading"

---

## Sorting Options

Sort your library by:

- **Title (A-Z)** - Alphabetical order
- **Recently Added** - Latest favorites first
- **Last Read** - Most recently read first
- **Update Date** - Latest updated manga first

Click column headers to change sort direction (ascending/descending).

---

## Library Actions

### Bulk Operations

Select multiple manga to:

- Add to collection
- Remove from library
- Mark as read/unread
- Download all chapters

**How to Select:**

1. Enable selection mode
2. Check boxes on manga cards
3. Choose action from toolbar
4. Confirm operation

### Individual Actions

Right-click any manga card for quick actions:

- View details
- Mark as read
- Add to collection
- Remove from library
- Check for updates
- Download chapters

---

## Checking for Updates

Find new chapters for your favorites:

### Manual Check

1. Click **"Check for Updates"** button in Library
2. DexReader queries MangaDex for all favorites
3. Wait for scan to complete
4. New chapters highlighted with badge

### Automatic Check (Optional)

Enable in Settings:

1. Go to Settings → General
2. Toggle "Check for updates on startup"
3. Updates checked every time you launch DexReader

### Update Notifications

- Badge shows number of new chapters
- Manga cards with updates highlighted
- Click to view new chapters

---

## Include Downloaded Titles Toggle

Filter your library view:

**Toggle ON (default):**

- Shows all favorited manga
- Includes titles with downloaded chapters

**Toggle OFF:**

- Hides manga with downloaded chapters
- Shows only titles without offline chapters
- Useful for seeing what needs downloading

**Use Case:**

- Planning offline reading
- Managing storage space
- Focusing on streaming-only titles

---

## Reading Status Tracking

Track your progress for each manga:

### Status Options

- **Reading** - Currently reading
- **Completed** - Finished reading
- **On Hold** - Paused temporarily
- **Dropped** - Stopped reading
- **Plan to Read** - Bookmarked for later

### Setting Status

1. Open manga detail page
2. Click status dropdown
3. Select desired status
4. Auto-saves

### Status Benefits

- Organize library by reading state
- Filter with advanced search syntax
- Track overall progress
- Export reading data

---

## Library Statistics

View stats about your collection:

- Total manga in library
- Reading vs. completed counts
- Total chapters read
- Reading time (estimated)

Access via Library → Statistics

---

## Organizing Tips

### Best Practices

**Use Collections for States:**

```
- Currently Reading
- Completed
- Plan to Read
- On Hold
- Dropped
```

**Use Collections for Genres:**

```
- Action & Adventure
- Romance & Drama
- Comedy & Slice of Life
- Horror & Thriller
```

**Use Collections for Scheduling:**

```
- Daily Reads
- Weekly Follows
- Monthly Check-ins
```

### Maintenance

**Weekly:**

- Check for new chapter updates
- Update reading statuses
- Move finished manga to "Completed"

**Monthly:**

- Clean up "On Hold" collection
- Remove dropped manga from favorites
- Review "Plan to Read" list

---

## Import/Export

Transfer your library data:

- **Import from Mihon/Tachiyomi** - Transfer Android library
- **Export to DexReader format** - Backup your data
- **Export to Tachiyomi format** - Cross-platform compatibility

See **[Import & Export](Import-and-Export)** for detailed instructions.

---

## Troubleshooting

### Manga Not Appearing in Library

- Verify heart icon is filled (favorited)
- Check if filters are hiding it
- Try refreshing the view

### Search Not Finding Manga

- Check filter syntax spelling
- Verify manga has matching metadata
- Try simpler search terms

### Updates Not Showing

- Manually trigger update check
- Verify internet connection
- Check MangaDex API status

---

## Next Steps

- **[Browse & Search](Browse-and-Search)** - Find more manga to add
- **[Reading Manga](Reading-Manga)** - Start reading your library
- **[Downloads](Downloads)** - Download for offline reading
- **[Import & Export](Import-and-Export)** - Backup or transfer library
