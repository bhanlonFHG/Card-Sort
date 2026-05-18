# Elk Horn Ridge — Feature Priorities Card Sort
### FHG Builders | 424 Elkhorn Ridge Trail, Fraser CO

A browser-based feature priority tool for residential design discovery. Clients drag 145 feature cards across 15 categories into four priority tiers. Results can be copied to clipboard and pasted into an email.

---

## Deploy to GitHub Pages (5 minutes)

### Step 1 — Create a repository
1. Go to [github.com/new](https://github.com/new)
2. Name it something like `elkhorn-card-sort`
3. Set to **Private** (recommended for client tools)
4. Click **Create repository**

### Step 2 — Upload files
On the empty repo page, click **"uploading an existing file"** and drag in:
```
index.html
.nojekyll
README.md
```

### Step 3 — Enable GitHub Pages
1. Go to **Settings → Pages**
2. Source: **Deploy from branch**
3. Branch: `main` | Folder: `/ (root)`
4. Click **Save**

### Step 4 — Share the URL
After ~60 seconds your tool is live at:
```
https://yourusername.github.io/elkhorn-card-sort/
```

Send that URL to clients. Works on any browser, any device. No login required.

---

## How it works

- **15 categories** — Entry, Living, Kitchen, Primary Suite, Primary Bath, Bedrooms, Bathrooms, Office, Lower Level, Outdoor Living, Garage, Technology, Storage, Mountain & Site, Architectural Character
- **145 cards** total — drag each into Must have / Important / Nice to have / Not important
- **Green dot** on category tab = fully sorted
- **Progress bar** tracks overall completion
- **Conflicts** surface automatically on the Results screen when opposing items land in the top two tiers
- **Copy results** generates a clean plain-text summary — paste directly into email

---

## Customizing cards

All card data lives in `index.html` near the bottom of the file in the `CATS` variable. To edit:

1. Open `index.html` in any text editor (VS Code, Notepad++, TextEdit)
2. Find `var CATS =` — this is the full card list organized by category
3. Edit `"label"` values to rename cards, or add/remove objects from a category's `"cards"` array
4. Save and re-upload to GitHub — Pages redeploys in ~60 seconds

**Important:** Keep all strings in double quotes. Do not use apostrophes in card labels (use "and" instead of "&").

---

## Keyboard shortcuts (Sort view)

| Key | Action |
|-----|--------|
| ← → arrows or Prev/Next buttons | Navigate categories |

Drag and drop is the primary interaction. Cards can be moved between tiers at any time. Click the **×** on a sorted card to return it to the unsorted deck.

---

FHG Builders · Fraser, CO · fhgbuilders.com
