# ATAK | MESHTASTIC | MANET | | Off-grid comms Getting Started

### What is ATAK?: Originally developed for military use to share geospatial data in real-time. It provides a shared map for team members, similar to a mini-map in gaming.

![FOG ATAK IG](/assets/img/ATAK_Integration.jpg)

### 1. Hardware

- **Android devices** are preferred and fully supported (Samsung especially well-optimized)
- iOS (iTAK) available but known to be buggy with advanced features
- Windows (WinTAK) available; not all plugins supported but great for mission planning and base station setup.
- Consider refurbished Android smartphone for privacy/reduced digital signature
- Modern Android device will work; app requires extensive permissions

### 2. Downloading/Installing ATAK

- Two options: Google Play Store (simpler) or APK from tac.gov (complete)
- Play Store version easier but missing some plugins (like Reports plugin)
- tac.gov APK includes all public plugins; select desired plugins in zip download
- tac.gov requires account creation with 2FA (annoying but necessary for plugin access)
- Extensive setup wizard to prevent configuration errors (military-grade)

### 3. Compass

- **Compass rose** (top left): Toggle between north-up and direction-facing mode
- Tap-hold compass for submenu: rotation and 3D tilt options
- **Recommendation**: Keep map north-up and straight for field emergencies (prevents confusion under pressure)
- Rotation and tilt sensitive to moisture and gloves
- **Self-location button** (below compass): Snap view back to your exact position

### 4. Action Bar and Toolbar

- **Action bar** (top right): Quick-access menu for most-used features
- **Hamburger menu**: Opens toolbar with all other tools and plugins
- **Customizable**: Drag tools between action bar and toolbar for personalization
- Tap pencil icon in hamburger menu to edit layout
- Strategy: Keep frequently-used tools in action bar; everything else in toolbar
- **Tip**: Tap-hold anywhere on map to toggle action bar on/off if accidentally hidden

### 5. Helpful Settings to Change

- **Location privacy**: Turn off location permissions in Android OS if concerned about being tracked
- **Self-marker display**: Settings → Control Preferences → Additional Self-Coordinate Controls → set to "Do Not Display" (declutters screen if not using location)
- **Reporting preferences**: Settings → Call Sign & Device → Reporting Preferences → enable "Send Contact Information" to show up in contacts on shared servers
- **Hide location**: Check "Hide My Current Location" box to prevent physical location sharing while allowing point sharing
- **Phone number privacy**: Uncheck "Publish Phone Number" for safety (prevents accidental doxxing on shared servers)
- **Call sign**: Settings → Call Sign & Device → set appropriate call sign (for team/server use)

### 6. Importing Maps

- **Import tool** recognizes data type and places appropriately (KMZ, maps, images, etc.)
- Download ATAC maps XML files from GitHub (Joshua Fuller's ATAC Maps repository)
- Maps enable access to streaming sources: Google, Bing satellite, topographic, etc.
- Zip files contain only map layer links, not actual offline data
- Simple process: Import → Local SD → select zip file → copy/move to ATAC folder

### 7. Offline Maps

- **Downloader tool**: Access via arrow icon at bottom right of map tab
- **Select area**: Choose shape (rectangle, polygon, etc.) using three-point entry system
- **Zoom level selection**: Sliders control detail level (coarse for wide areas, fine for urban)
- **Caching benefit**: While streaming, ATAC automatically caches viewed areas for emergency use
- **Tile sets**: Download and organize multiple offline map regions
- **Local mode**: Toggle switch at bottom to use only offline maps (no streaming needed)
- **Timeline management**: Download maps during prep time; if emergency occurs, use cached data

### 8. Overlay Manager

- **Layer icon** opens overlay manager showing all data organized by type (markers, attachments, images, etc.)
- **Toggle visibility**: Turn overlays on/off without deleting
- **Delete or hide**: Remove unneeded data or keep hidden for later use
- **KMZ management**: Can disable specific folders within imported KMZ files
- Useful for selective data display when given large products from others

### 9. Point Dropper Tool

- **Four main military point types**:
  - Yellow quadrifoil = Unknown units
  - Green square = Neutral/Partner nation
  - Red diamond = Enemy
  - Blue rectangle = Friendly
- Based on Military Standard 2525 for rapid identification
- **Symbol dropdown**: Change to aircraft, vessels, emergency management symbols, or custom icons
- **Radial menu** (tap placed point):
  - Trash icon (6:00): Delete point
  - Edit button (5:00): Change symbol, add remarks/notes, set status
  - Move tool (8:00): Reposition point
  - Tracking toggle (4:00): Enable breadcrumb trail

### 10. Tracking Points

- **Enable tracking**: Toggle on any point to create breadcrumb trail as it moves
- **Use cases**: Track lost persons, track enemy movement, log personal GPS trail
- **Export tracking data**: Tap-hold tracking button → search option → export in multiple formats (GPX, KML, etc.)
- **Timestamped**: Data includes timestamps for playback in Google Earth
- **Handoff capability**: Easily transfer tracking data between SAR teams or shift changes
- Vastly faster than legacy GPS device workflows

### Key Takeaways

- ATAC is a powerful geospatial situational awareness tool, not a replacement for basic skills, training, or paper maps
- Core design: Useful when situations go sideways
- Free for civilians; punch above your weight in capabilities
- Learning curve worth the effort: endless customization and professional applications
- Works best with preparation and practice
