# iOS Settings Page — Pixel-Perfect Spec
# Target: Edge App Settings Page (iOS 26 style)
# Use this spec to fix the current implementation

---

## CRITICAL ISSUES TO FIX (compared to current output)

1. **Icon size is too large** — must be exactly 29×29pt, NOT 40px or larger
2. **Icon corner radius is too large** — must be 6.63pt (NOT 12px or 50%)
3. **Row height is too tall** — must be exactly 44pt
4. **Section cards have wrong corner radius** — must be 10pt
5. **Section header text is wrong case** — "Allow Edge to Access" NOT "ALLOW EDGE TO ACCESS"
6. **Card margins are wrong** — exactly 16pt left and right from screen edge
7. **Divider starts at wrong position** — must align with text start, NOT icon left edge

---

## PAGE LAYOUT

```
Screen background:  #F2F2F7  (systemGroupedBackground)
Safe area padding:  top 0, left 0, right 0
Content padding:    horizontal 0 (cards handle their own margins)
Scroll:             vertical, no horizontal
```

---

## NAVIGATION BAR

```
Height:             44pt
Background:         blur/translucent (not solid white, not colored)
Title text:         "Edge"
Title font:         SF Pro Text, Semibold, 17pt
Title color:        #000000
Title alignment:    center
Back button:        "< Edge"  (chevron.left + "Edge")
Back button font:   SF Pro Text, Regular, 17pt
Back button color:  #007AFF
```

---

## SECTION HEADER

```
Font:               SF Pro Text, Regular, 13pt
Color:              rgba(60, 60, 67, 0.6)  →  hex approx #8A8A8E
Case:               Title Case  (NOT ALL CAPS)
Left padding:       36pt from screen edge  (16pt card margin + 20pt inner)
Bottom margin:      6pt (gap between header text and card top)
Top margin:         22pt (gap between previous card bottom and this header)
```

Examples:
- ✅ "Allow Edge to Access"
- ✅ "Preferred Language"
- ❌ "ALLOW EDGE TO ACCESS"

---

## CARD (Grouped Section Container)

```
Background:         #FFFFFF
Corner radius:      10pt
Left margin:        16pt  (from screen edge)
Right margin:       16pt  (from screen edge)
Width:              screen_width - 32pt
Shadow:             NONE
Border:             NONE
Overflow:           hidden (clips child corners)
```

---

## LIST ROW — Standard

```
Height:             44pt  (EXACT — do not use min-height or auto)
Background:         #FFFFFF
Left padding:       16pt  (from card edge, so 32pt from screen edge)
Right padding:      16pt  (from card edge)
Vertical alignment: center
```

### Row with Icon + Title + Chevron (e.g. Siri, Search, Language)

```
[16pt][ICON 29×29][12pt][TITLE][flex space][DETAIL TEXT][6pt][CHEVRON][16pt]

Icon container:
  - Size:           29×29pt
  - Corner radius:  6.63pt  (≈ 22.8% of width — this is the iOS standard)
  - Overflow:       hidden

Icon glyph:
  - Color:          #FFFFFF
  - Size:           ~17pt (SF Symbol, scale to fit ~60% of container)
  - Weight:         Regular to Medium

Title:
  - Font:           SF Pro Text, Regular, 17pt
  - Color:          #000000
  - Vertical:       center

Detail text (right side, e.g. "WLAN & Cellular", "English", "Edge"):
  - Font:           SF Pro Text, Regular, 17pt
  - Color:          rgba(60, 60, 67, 0.6)  →  #8A8A8E
  - Margin right:   6pt (gap before chevron)

Chevron:
  - Icon:           chevron.right  (SF Symbol)
  - Color:          #C7C7CC
  - Size:           ~13pt
  - Weight:         Semibold
  - Right padding:  16pt
```

### Row with Icon + Title + Toggle (e.g. Background App Refresh)

```
[16pt][ICON 29×29][12pt][TITLE][flex space][TOGGLE][16pt]

Toggle:
  - Width:          51pt
  - Height:         31pt
  - On color:       #34C759  (systemGreen)
  - Off track:      #E5E5EA
  - Thumb:          white circle, slight shadow
  - DO NOT resize the toggle — 51×31 is system-fixed
```

### Row without Icon (e.g. Default Browser App, Allow Cross-Website Tracking)

```
[20pt][TITLE][flex space][DETAIL / TOGGLE][16pt]

Note: No icon, no icon placeholder space.
Left padding increases to 20pt (from card edge).
```

---

## DIVIDERS BETWEEN ROWS

```
Color:              #C6C6C8
Height:             0.33pt  (NOT 1px)
Left start:         aligns with title text start  
                    → with icon rows: 16 + 29 + 12 = 57pt from card edge
                    → without icon rows: 20pt from card edge
Right end:          flush to card right edge (no right padding)
Last row in group:  NO divider
```

---

## ICON SPECS PER ROW

### Siri
```
Background:   radial/linear gradient
  - Colors:   #FF2D55 → #BF5AF2 → #5E5CE6 → #32D74B
  - Direction: diagonal top-left to bottom-right
Glyph:        custom Siri waveform (5 vertical bars, heights: low-mid-high-mid-low)
Glyph color:  white
```

### Search
```
Background:   #8E8E93  (systemGray)
Glyph:        magnifyingglass  (SF Symbol)
Glyph color:  white
```

### Background App Refresh
```
Background:   #8E8E93  (systemGray)
Glyph:        arrow.clockwise  (SF Symbol)
Glyph color:  white
```

### Wireless Data
```
Background:   #34C759  (systemGreen)
Glyph:        wifi  or  antenna.radiowaves.left.and.right  (SF Symbol)
Glyph color:  white
```

### Language
```
Background:   #007AFF  (systemBlue)
Glyph:        globe  (SF Symbol)
Glyph color:  white
```

---

## FULL PAGE STRUCTURE (top to bottom)

```
NavigationBar: "Edge"  (back button: "< Edge")

[22pt gap]

SectionHeader: "Allow Edge to Access"
[6pt gap]
Card {
  Row: [SiriIcon]    "Siri"                        [>]
  Divider (57pt inset)
  Row: [SearchIcon]  "Search"                      [>]
  Divider (57pt inset)
  Row: [RefreshIcon] "Background App Refresh"      [Toggle ON]
  Divider (57pt inset)
  Row: [WifiIcon]    "Wireless Data"  "WLAN & Cellular"  [>]
}

[35pt gap]

Card {
  Row: (no icon)     "Default Browser App"   "Edge"  [>]
}

[35pt gap]

Card {
  Row: (no icon)     "Allow Cross-Website Tracking"  [Toggle OFF]
}

[22pt gap]

SectionHeader: "Preferred Language"
[6pt gap]
Card {
  Row: [GlobeIcon]   "Language"              "English"  [>]
}
```

---

## COMMON MISTAKES TO AVOID

| Wrong | Correct |
|-------|---------|
| Icon border-radius: 50% (circle) | border-radius: 6.63pt |
| Icon size: 40px or 44px | Icon size: 29pt × 29pt |
| Row height: auto or 56px | Row height: 44pt exactly |
| Section header: ALL CAPS | Section header: Title Case |
| Card margin: 20px | Card margin: 16pt each side |
| Divider from left edge of icon | Divider from left edge of text |
| Toggle size: custom | Toggle: 51×31pt system size |
| Chevron color: #999 | Chevron color: #C7C7CC |
| Detail text color: #666 | Detail text color: rgba(60,60,67,0.6) |
| Card shadow present | Card shadow: NONE |
| Card border present | Card border: NONE |

---

## TYPOGRAPHY SUMMARY

| Element | Font | Size | Weight | Color |
|---------|------|------|--------|-------|
| Nav title | SF Pro Text | 17pt | Semibold | #000000 |
| Nav back | SF Pro Text | 17pt | Regular | #007AFF |
| Row title | SF Pro Text | 17pt | Regular | #000000 |
| Row detail | SF Pro Text | 17pt | Regular | rgba(60,60,67,0.6) |
| Section header | SF Pro Text | 13pt | Regular | rgba(60,60,67,0.6) |

---

## SPACING SUMMARY

| Element | Value |
|---------|-------|
| Screen horizontal margin | 16pt |
| Row inner left padding | 16pt (from card edge) |
| Row inner right padding | 16pt (from card edge) |
| Icon size | 29×29pt |
| Icon corner radius | 6.63pt |
| Icon → text gap | 12pt |
| Row height | 44pt |
| Card corner radius | 10pt |
| Card → card gap | 35pt |
| Section header → card gap | 6pt |
| Divider thickness | 0.33pt |
| Divider left inset (with icon) | 57pt from card edge |
| Divider left inset (no icon) | 20pt from card edge |
