# ATAK | MESHTASTIC | MANET | Off-grid comms: Getting Started

### What is ATAK?: Originally developed for military use to share geospatial data in real-time. It provides a shared map for team members, similar to a mini-map in gaming.

![FOG ATAK IG](/assets/img/ATAK_Integration.jpg)

### 1. Hardware

- **Android devices** are preferred and fully supported (Samsung especially well-optimized)
- iOS (iTAK) available but known to be buggy with advanced features
- Windows (WinTAK) available; not all plugins supported but great for mission planning and base station setup.
- Consider refurbished Android smartphone for privacy/reduced digital signature
- Modern Android device will work; app requires extensive permissions

### 2. Downloading/Installing ATAK

- Two options: Google Play Store (simpler) or APK from tak.gov (additional plugins)
- Play Store version easier but missing some plugins (ok for most user)
- tak.gov APK includes all public plugins; select desired plugins in zip download
- tak.gov requires account creation with 2FA (annoying but necessary for plugin access)
- Extensive setup wizard to prevent configuration errors

![ATAK-CIV TAK.GOV](/assets/img/atakciv-tak.gov.jpg)
![ATAK-CIV TAK.GOV](/assets/img/atakciv-plugin-tak.gov.jpg)

![ATAK-CIV PLAYSTORE](/assets/img/atakciv-playstore.jpg)

![ATAK-CIV PLAYSTORE](/assets/img/atakciv-eula.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision1.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision2.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision3.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision4.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision5.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision6.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-permision7.jpg)
![ATAK-CIV PLAYSTORE](/assets/img/atakciv-welcome.jpg)

### 3. Compass

- **Compass rose** (top left): Toggle between north-up and direction-facing mode
- Tap-hold compass for submenu`: rotation and 3D tilt options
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

### 5. Importing Maps

- **Import tool** recognizes data type and places appropriately (KMZ, maps, images, etc.)
- Download ATAk maps XML files from GitHub https://github.com/joshuafuller/ATAK-Maps
- Maps enable access to streaming sources: Google, Bing satellite, topographic, etc.
- Zip files contain only map layer links, not actual offline data
- Import → Local SD → select zip file → copy/move to ATAk folder

![ATAK Maps](/assets/img/atakmaps.jpg)
![ATAK Maps](/assets/img/atak-import1.jpg)
![ATAK Maps](/assets/img/atak-import2.jpg)
![ATAK Maps](/assets/img/atak-import3.jpg)
![ATAK Maps](/assets/img/atak-import4.jpg)

### 6. Offline Maps

- **Select area**: Choose shape (rectangle, polygon, etc.) using three-point entry system
- **Zoom level selection**: Sliders control detail level (coarse for wide areas, fine for urban)
- **Caching benefit**: While streaming, ATAk automatically caches viewed areas for emergency use
- **Tile sets**: Download and organize multiple offline map regions
- **Local mode**: Toggle switch at bottom to use only offline maps (no streaming needed)
- **Timeline management**: Download maps during prep time; if emergency occurs, use cached data

![ATAK Offline Map](/assets/img/atak-offline1.jpg)
![ATAK Offline Map](/assets/img/atak-offline2.jpg)
![ATAK Offline Map](/assets/img/atak-offline3.jpg)
![ATAK Offline Map](/assets/img/atak-offline5.jpg)
![ATAK Offline Map](/assets/img/atak-offline6.jpg)

### 7. Overlay Manager

- **Layer icon** opens overlay manager showing all data organized by type (markers, attachments, images, etc.)
- **Toggle visibility**: Turn overlays on/off without deleting
- **Delete or hide**: Remove unneeded data or keep hidden for later use
- **KMZ management**: Can disable specific folders within imported KMZ files
- Useful for selective data display when given large products from others

### 8. Point Dropper Tool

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

### 9. Tracking Points

- **Enable tracking**: Toggle on any point to create breadcrumb trail as it moves
- **Use cases**: Track lost persons, track enemy movement, log personal GPS trail
- **Export tracking data**: Tap-hold tracking button → search option → export in multiple formats (GPX, KML, etc.)
- **Timestamped**: Data includes timestamps for playback in Google Earth
- **Handoff capability**: Easily transfer tracking data between SAR teams or shift changes
- Vastly faster than legacy GPS device workflows

### Key Takeaways

- ATAk is a powerful geospatial situational awareness tool, not a replacement for basic skills, training, or paper maps
- Free for civilians;
- Learning curve worth the effort: endless customization and professional applications
- Works best with preparation and practice
