# Troubleshooting Guide

Solutions to common issues in DexReader.

## Installation Issues

### Windows: "Windows protected your PC" warning

**Cause:** Unsigned application triggering SmartScreen.

**Solution:**

1. Click "More info"
2. Click "Run anyway"
3. DexReader will install normally

**Verification:** Download only from [official GitHub Releases](https://github.com/remichan97/DexReader/releases).

### macOS: "Cannot open because developer cannot be verified"

**Cause:** macOS Gatekeeper blocking unsigned app.

**Solution:**

1. Right-click DexReader.app
2. Select "Open"
3. Click "Open" in confirmation dialog
4. Subsequent opens will work normally

**Alternative:**

```bash
xattr -cr /Applications/DexReader.app
```

### Linux: AppImage won't run

**Cause:** File not executable or missing dependencies.

**Solution:**

```bash
# Make executable
chmod +x dexreader-*.AppImage

# Run
./dexreader-*.AppImage
```

**Missing FUSE:**

```bash
# Ubuntu/Debian
sudo apt install fuse libfuse2

# Fedora
sudo dnf install fuse fuse-libs

# Arch
sudo pacman -S fuse2
```

### Linux: .deb installation fails

**Error:** "Dependency issues"

**Solution:**

```bash
# Install dependencies first
sudo apt --fix-broken install

# Then install DexReader
sudo dpkg -i dexreader-*.deb
```

---

## Connection Issues

### "Failed to fetch manga" error

**Possible Causes:**

1. No internet connection
2. MangaDex API down
3. Rate limiting
4. Network firewall blocking

**Solutions:**

**Check Internet:**

```bash
# Test connection
ping mangadex.org
```

**Check MangaDex Status:**

- Visit <https://mangadex.org/>
- Check <https://status.mangadex.org/>

**Firewall Issues:**

- Allow DexReader through firewall
- Windows: Settings → Firewall → Allow an app
- macOS: System Preferences → Security → Firewall Options
- Linux: Check iptables/ufw rules

**VPN/Proxy:**

- Try disabling VPN temporarily
- Configure proxy in system settings
- Some regions may have MangaDex access restrictions

### Slow loading / timeout errors

**Causes:**

- Slow internet connection
- MangaDex server congestion
- Large manga chapters

**Solutions:**

1. **Reduce image quality:**
   - Settings → Reader → Image Quality → Medium/Low

2. **Clear cache:**
   - Settings → Advanced → Clear Cache

3. **Check bandwidth:**
   - Close other bandwidth-heavy applications
   - Pause downloads temporarily

4. **Try different time:**
   - MangaDex may be congested during peak hours
   - Try early morning or late night

### Proxy configuration

**System Proxy:**

DexReader uses system proxy settings.

**Windows:**

- Settings → Network & Internet → Proxy

**macOS:**

- System Preferences → Network → Advanced → Proxies

**Linux:**

```bash
# Environment variables
export HTTP_PROXY="http://proxy.example.com:8080"
export HTTPS_PROXY="https://proxy.example.com:8080"
```

---

## Reading Issues

### Pages won't load / blank pages

**Causes:**

- Network connectivity
- Corrupted cache
- Chapter unavailable

**Solutions:**

**Refresh page:**

1. Close reader
2. Reopen chapter
3. Pages should reload

**Clear image cache:**

1. Settings → Advanced → Clear Image Cache
2. Reopen chapter

**Verify chapter availability:**

- Open chapter on MangaDex website
- If unavailable there, it's a MangaDex issue

### Reader controls not responding

**Keyboard shortcuts not working:**

**Check:**

1. DexReader window has focus (click on it)
2. No other apps intercepting keys
3. Keyboard layout set correctly

**Try:**

- Use mouse controls instead
- Restart DexReader
- Check Settings → Shortcuts for conflicts

**Mouse controls not working:**

**Try:**

1. Toggle fullscreen mode (`F11`)
2. Restart reader
3. Check if page is still loading

### Zoom issues / page won't fit screen

**Problem:** Page too large or too small

**Solutions:**

**Reset zoom:**

- Press `Ctrl 0`
- Or double-click page

**Change fit mode:**

1. Open reader settings (bottom bar)
2. Select different fit option:
   - Fit to Width
   - Fit to Height
   - Fit to Screen
   - Original Size

**Persistent issues:**

- Try different reading mode
- Check display scaling (OS settings)
- Restart DexReader

### Double page mode not working correctly

**Pages in wrong order:**

**Check reading direction:**

1. Reader settings → Reading Direction
2. Should be "Right-to-Left" for manga
3. "Left-to-Right" for western comics

**Pages not paired correctly:**

- Some chapters have odd page counts
- First/last pages may appear alone (normal)
- Try single page mode if problematic

---

## Download Issues

### Downloads stuck at 0%

**Causes:**

- Internet connectivity
- MangaDex rate limiting
- Download queue full
- Chapter unavailable

**Solutions:**

**Cancel and retry:**

1. Go to Downloads view
2. Cancel stuck download
3. Wait 30 seconds
4. Retry download

**Check download queue:**

- Max 3 simultaneous downloads (default)
- Others wait in queue
- Be patient for queue to process

**Rate limiting:**

- MangaDex may limit download frequency
- Wait 5-10 minutes between retries
- Reduce parallel downloads (Settings)

### Download fails with error

**Common errors:**

**"Chapter not found":**

- Chapter removed from MangaDex
- Check if available on website
- Try different chapter

**"Network error":**

- Internet connection issue
- Retry download
- Check firewall/antivirus

**"Disk write error":**

- Insufficient storage space
- Check free space
- Clean up old downloads
- Change download location (Settings)

### Can't delete downloads

**"File in use" error:**

**Solutions:**

1. Close reader if chapter is open
2. Close other DexReader windows
3. Restart DexReader
4. Try again

**Permission errors:**

- Run as administrator (Windows)
- Check folder permissions
- Verify download location is writable

### Downloads disappearing

**Possible causes:**

- Antivirus quarantining files
- Disk corruption
- Manual file deletion
- Wrong download location

**Solutions:**

**Check antivirus:**

- Review quarantine/log
- Add DexReader to exceptions

**Verify download location:**

- Settings → Downloads → Download Location
- Check if files exist in that folder

**Database corruption:**

- Downloads view shows metadata
- Actual files may be missing
- Re-download chapters if needed

---

## Library Issues

### Manga missing from library

**Causes:**

- Not favorited
- Filters hiding it
- Database issue

**Solutions:**

**Check favorite status:**

1. Search for manga in Browse
2. Verify heart icon is filled
3. Re-favorite if needed

**Check filters:**

1. Go to Library view
2. Clear all search/filters
3. Check if manga appears

**Database refresh:**

1. Settings → Advanced → Rebuild Library Index
2. Wait for completion
3. Check library again

### "Check for updates" not finding new chapters

**Possible causes:**

- No internet connection
- MangaDex API issue
- No new chapters actually available
- Cache outdated

**Solutions:**

**Verify manually:**

- Check manga on MangaDex website
- Confirm new chapters exist
- Note chapter numbers/dates

**Force refresh:**

1. Open manga detail page
2. Pull to refresh / click refresh button
3. Check again

**Clear cache and retry:**

1. Settings → Advanced → Clear Cache
2. Run "Check for updates" again

### Advanced search syntax not working

**Common mistakes:**

**Incorrect:**

```
status = reading
tag:action,romance
author: Oda
```

**Correct:**

```
status:reading
tag:action tag:romance
author:"Oda Eiichiro"
```

**Rules:**

- Use `:` not `=`
- Separate multiple filters with spaces
- Use quotes for multi-word values
- No commas between filters

**Still not working:**

- Check spelling of filter names
- Verify manga has matching metadata
- Try simpler search first

---

## Performance Issues

### DexReader slow to start

**Causes:**

- Large library
- Antivirus scanning
- Low disk space
- Startup checks enabled

**Solutions:**

**Disable startup checks:**

- Settings → General → Uncheck "Check for updates on startup"

**Antivirus exclusion:**

- Add DexReader to antivirus exceptions
- Windows Defender: Settings → Add exclusion

**Free up disk space:**

- Delete old downloads
- Clear cache
- Remove unused programs

**Upgrade hardware:**

- DexReader runs well on modest hardware
- Consider SSD if using HDD
- More RAM helps with large libraries

### High memory usage

**Normal behavior:**

- 200-400 MB idle
- 500-800 MB when reading (image cache)
- Spikes during downloads

**Excessive usage (>1-2 GB):**

**Solutions:**

1. Close unused DexReader windows
2. Clear image cache
3. Reduce parallel downloads
4. Restart DexReader

**Memory leak suspected:**

- Note exact steps to reproduce
- Report issue on GitHub with details

### UI feels laggy

**Causes:**

- Integrated graphics
- Many background tasks
- Large library
- Outdated GPU drivers

**Solutions:**

**Hardware acceleration:**

1. Settings → Advanced → Enable Hardware Acceleration
2. Restart DexReader

**Reduce visual effects:**

- Use less demanding theme
- Disable animations (if option available)

**Update drivers:**

- Update GPU drivers (NVIDIA, AMD, Intel)
- Restart after update

**Close background apps:**

- Free up system resources
- Close browser tabs
- Pause other downloads

---

## Database Issues

### "Database locked" error

**Cause:** Multiple DexReader instances or corrupted lock.

**Solution:**

**Close all instances:**

1. Close all DexReader windows
2. Check Task Manager/Activity Monitor
3. End any lingering processes
4. Restart DexReader

**Remove lock file:**

```bash
# Windows
del %APPDATA%\DexReader\library.db-lock

# macOS/Linux
rm ~/Library/Application\ Support/DexReader/library.db-lock
```

### "Database corrupted" error

**Critical issue:** Requires database recovery.

**Recovery steps:**

**1. Backup current database:**

```bash
# Windows
copy %APPDATA%\DexReader\library.db %USERPROFILE%\Desktop\library-backup.db

# macOS
cp ~/Library/Application\ Support/DexReader/library.db ~/Desktop/library-backup.db

# Linux
cp ~/.config/DexReader/library.db ~/library-backup.db
```

**2. Export library (if possible):**

- Settings → Data Management → Export Library
- Save backup file

**3. Rebuild database:**

- Settings → Advanced → Rebuild Database
- Or delete `library.db` and restart

**4. Import backup:**

- Import previously exported library

**Prevention:**

- Regular exports/backups
- Don't force quit DexReader
- Ensure clean shutdowns

### Migration errors on app update

**Error:** "Database schema version mismatch"

**Cause:** Failed automatic migration.

**Solution:**

**Automatic retry:**

1. Close DexReader
2. Restart (migration retries)

**Manual migration:**

1. Export library first (if possible)
2. Delete database file
3. Restart DexReader
4. Import backup

**Rollback:**

1. Uninstall current version
2. Install previous version
3. Export library
4. Update to latest
5. Import library

---

## Settings Issues

### Settings not saving

**Causes:**

- Permission issues
- Disk full
- App crash during save
- Corrupted preferences file

**Solutions:**

**Check permissions:**

- Verify write access to data directory
- Run as administrator (Windows)

**Reset preferences:**

```bash
# Windows
del %APPDATA%\DexReader\preferences.json

# macOS
rm ~/Library/Application\ Support/DexReader/preferences.json

# Linux
rm ~/.config/DexReader/preferences.json
```

**Reapply settings:**

- Settings reset to defaults
- Reconfigure as needed

### Theme not applying

**Solutions:**

1. Change theme again in Settings
2. Restart DexReader
3. Clear cache
4. Reset preferences (as above)

---

## Update Issues

### Update fails to install

**Windows:**

- Close DexReader completely
- Run installer as administrator
- Disable antivirus temporarily
- Install to same location

**macOS:**

- Drag new app to Applications (replace old)
- Allow "Replace" in dialog
- Launch new version

**Linux:**

- Replace AppImage file
- Or reinstall .deb package
- Restart app

### Features missing after update

**Check version:**

- Help → About DexReader
- Verify version number matches release

**Clear cache:**

- Settings → Advanced → Clear Cache
- Restart DexReader

**Reinstall:**

- Uninstall completely
- Download fresh installer
- Install again
- Import library backup

---

## Getting Help

### Reporting Issues

**Before reporting:**

1. Check this troubleshooting guide
2. Search existing GitHub Issues
3. Try basic solutions (restart, clear cache)
4. Reproduce the issue

**When reporting on GitHub:**

Include:

- **DexReader version:** Help → About
- **Operating System:** Windows/macOS/Linux + version
- **Description:** Clear explanation of issue
- **Steps to reproduce:** Exact steps to trigger issue
- **Expected behavior:** What should happen
- **Actual behavior:** What actually happens
- **Screenshots/logs:** If applicable

**Log locations:**

- Windows: `%APPDATA%\DexReader\logs\`
- macOS: `~/Library/Logs/DexReader/`
- Linux: `~/.config/DexReader/logs/`

### Emergency Recovery

**Complete reset (last resort):**

**1. Backup data:**

- Export library (if possible)
- Copy download folder
- Note any custom settings

**2. Uninstall DexReader**

**3. Delete data directory:**

```bash
# Windows
rmdir /s %APPDATA%\DexReader

# macOS
rm -rf ~/Library/Application\ Support/DexReader

# Linux
rm -rf ~/.config/DexReader
```

**4. Fresh install:**

- Download latest version
- Install normally
- Import library backup
- Reconfigure settings

---

## Still Need Help?

1. **Search Documentation:**
   - [User Guide](User-Guide)
   - [FAQ](FAQ)
   - Feature-specific guides

2. **Check GitHub Issues:**
   - [Open Issues](https://github.com/remichan97/DexReader/issues)
   - Someone may have solved your problem

3. **Ask the Community:**
   - [GitHub Discussions](https://github.com/remichan97/DexReader/discussions)
   - Friendly community support

4. **Report a Bug:**
   - [New Issue](https://github.com/remichan97/DexReader/issues/new)
   - Follow issue template

Remember to always backup your library before major troubleshooting steps!
