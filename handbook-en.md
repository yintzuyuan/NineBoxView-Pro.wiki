> **Language**: [EN](Handbook) | [繁](Handbook-zh-Hant) | [简](Handbook-zh-Hans) | [日](Handbook-ja) | [한](Handbook-ko)

---

# NineBoxView Pro User Handbook

## Product Introduction

NineBoxView Pro is a nine-box grid preview plugin designed specifically for Glyphs.app, allowing type designers to instantly preview the combination of the glyph being edited with surrounding glyphs. Through the intuitive nine-box grid interface, you can quickly observe the visual balance, spacing coordination, and overall typographic harmony of glyphs in different positions.

### Core Values

- **Real-time Preview**: The nine-box grid automatically updates as you edit, showing changes instantly
- **Flexible Combinations**: Use the Reference Glyphs feature to quickly test different glyph combinations
- **Precise Control**: Lock specific glyphs to designated positions using the Lock Glyphs feature
- **Seamless Integration**: Perfectly integrated with Glyphs.app's native workflow

### Use Cases

- **Spacing Adjustment**: Observe the spacing relationship between a glyph and its neighboring glyphs
- **Visual Balance**: Check the visual weight of glyphs in different contexts
- **Typography Testing**: Simulate various glyph combinations in actual typesetting
- **Quality Assurance**: Quickly identify issues with glyphs in different combinations

---

## Interface Overview

### Main Window Structure

The NineBoxView Pro main window consists of three main sections:

#### 1. Nine-Box Grid Display Area (Center)

The nine-box grid is the core area of the plugin, displaying glyphs in a 3x3 grid layout:

```
| 6 | 7 | 8 |  <- Top row
| 3 | 4 | 5 |  <- Middle row
| 0 | 1 | 2 |  <- Bottom row
```

- **Position 4 (Center)**: Always displays the glyph currently being edited
- **Other 8 positions**: Display reference glyphs or locked glyphs

#### 2. Bottom Toolbar

From left to right:

| Icon | Function | Description |
|------|----------|-------------|
| Sun/Moon | Light/Dark Mode Toggle | Switch the display mode of the grid area (excluding sidebar) |
| Eye | Display Toggle | Toggle the display of reference and locked glyphs. When off, the grid shows only the current editing glyph |
| Panel | Sidebar Toggle | Show/Hide the sidebar panel |

> **Tip**: When the main window is not in focus, toolbar icons become translucent (rather than hidden) so you can still see their positions while editing.

#### 3. Sidebar Panel (Right Side)

The sidebar is divided into two sections:

**Top: Reference Glyphs Section**

- Title bar: "Reference Glyphs" + Clear button (trash icon, on the right side of the title bar)
- Multi-line text input field (supports various input formats)

**Bottom: Lock Glyphs Section** (collapsible)

- Title bar: "Lock Glyphs" + Collapse/Expand button + Clear All button (trash icon, on the right side of the title bar)
- 3x3 lock position button grid
- Central lock/unlock button (locked/unlocked padlock icon)

---

## Nine-Box Grid Explained

### Position Numbering System

The nine-box grid uses a numbering system consistent with macOS coordinate system (Y-axis pointing up):

```
+-----+-----+-----+
|  6  |  7  |  8  |  <- Row 2 (Top)
+-----+-----+-----+
|  3  |  4  |  5  |  <- Row 1 (Middle)
+-----+-----+-----+
|  0  |  1  |  2  |  <- Row 0 (Bottom)
+-----+-----+-----+
```

### Position Characteristics

| Position | Description | Lockable |
|----------|-------------|----------|
| 0-3, 5-8 | Surrounding positions, display reference or locked glyphs | Yes |
| 4 | Center position, always displays the current editing glyph | No |

### Display Priority

Each position's content follows this priority order:

1. **Locked Glyph** (highest priority): If the position is locked, display the locked glyph
2. **Reference Glyph**: If lock feature is off or the position is not locked, randomly select from reference glyphs
3. **Current Editing Glyph**: If no reference glyphs and not locked, display the current editing glyph
4. **Empty**: Only displays empty when there's no current editing glyph

---

## Reference Glyphs Feature

### How It Works

The Reference Glyphs feature lets you quickly specify a set of glyphs, which the system automatically distributes randomly to empty positions in the grid (positions not locked). Clicking the grid display area or updating the input content will re-randomize the reference glyphs, letting you see various combination effects.

### Input Formats

NineBoxView Pro supports two main input format categories, which can be mixed in a single input:

#### 1. Direct Character Input (no slash needed)

Enter any characters directly, and the system will automatically split them:

- **East Asian characters**: `永遠不變` -> splits into `永` `遠` `不` `變` (four glyphs)
- **Latin letters**: `Hello` -> splits into `H` `e` `l` `l` `o` (five glyphs)
- **Punctuation marks**: `。，！？`
- **Emoji**: `😀🎉✨`

#### 2. Slash Format (requires `/` prefix)

Use the `/` prefix for the following types:

**Nice Name (Glyph name)**:

```text
/a /b /c
/notdef
/adieresis.salt
/uni6C38      # Chinese character "永" (uniXXXX format, 4-digit hex)
/u28023       # Supplementary Plane character (uXXXXX format, 5-digit hex)
```

**Unicode Encoding (pure hexadecimal)**:

```text
/6C38         # Chinese character "永" (4 digits)
/0061         # Latin small letter a (4 digits)
/1F600        # Emoji 😀 (5 digits)
```

> **Note**: The `uni` prefix is only for BMP range (4 digits), such as `/uni6C38`; the `u` prefix is for supplementary planes (5-6 digits), such as `/u1F600`; the convenience format allows direct hexadecimal encoding (4-6 digits), such as `/6C38`. Except for direct character input, all formats must have the `/` prefix.

### Separator Rules

- **Space**: Single or multiple spaces
- **Line break**: Enter/Return key
- **Tab**: Tab character

Example (the following three formats have the same effect):

```text
# Method 1: Space-separated
a b c 永

# Method 2: Line-separated
a
b
c
永

# Method 3: Mixed
a b
c 永
```

### Mixed Format Example

You can mix direct characters and slash formats in a single input:

```text
永遠 Hello /uni6C38 /notdef
/a /b /c 😀
```

The system will parse and split them into individual glyphs in real-time.

### Operations

#### Entering Reference Glyphs

1. Click the reference glyph input field in the sidebar
2. Enter glyphs (using any supported format)
3. The system parses the input in real-time and automatically redraws the grid (no need to press Enter)

#### Clearing Reference Glyphs

- **Clear button**: Click the trash icon on the right side of the title bar
- **Manual deletion**: Select and delete text in the input field

#### Toggling Reference and Lock Glyphs Display

Click the eye icon button in the bottom toolbar to quickly toggle the reference and lock glyphs feature:

- **On**: Reference glyphs display in unlocked positions, locked glyphs display in locked positions
- **Off**: Hide all reference and locked glyphs, the grid shows only the current editing glyph (equivalent to temporarily disabling all sidebar settings)

#### Quick Paste

When the NineBoxView window is in focus, you can paste text directly to the reference glyph input area using keyboard shortcuts:

| Shortcut | Description |
|----------|-------------|
| `Cmd+V` | Append clipboard content to existing reference glyphs (separated by space) |
| `Option+Cmd+V` | Replace all existing reference glyphs with clipboard content |

This feature lets you quickly add reference glyphs without switching focus to the sidebar.

### Invalid Glyph Marking

When entered glyphs don't exist in the current font, the system marks them with a **red underline** (similar to spell-check style in word processors):

```text
a b notdef 永 <- assuming "notdef" doesn't exist in the font
    ~~~~~~
    red underline marking
```

Invalid glyphs can remain in the input field for later use when the font is updated.

### Random Arrangement Mechanism

- **Trigger timing**: Clicking the grid display area, or when reference glyph input content is updated (switching the current editing glyph doesn't trigger)
- **Arrangement scope**: Re-arranges all surrounding grid positions (including locked positions), but locked positions appear unchanged visually since they're covered by locked glyphs
- **Randomness**: Each arrangement result is different, helping you discover various combination issues

---

## Lock Glyphs Feature

### How It Works

The Lock Glyphs feature lets you "pin" specific glyphs to designated positions in the grid, unaffected by random arrangement of reference glyphs. This is very useful for testing specific glyph combinations or checking spacing in fixed arrangements.

### Differences from Reference Glyphs

| Item | Reference Glyphs | Lock Glyphs |
|------|------------------|-------------|
| Display position | Randomly distributed to empty positions | Fixed at specified position |
| Arrangement | Re-randomized on grid click or input update | Position unchanged |
| Priority | Lower (covered by locked glyphs) | Higher (displays first) |
| Use case | Observe multiple combinations | Test specific combinations |

### Operations

#### 1. Click Button to Set

**Empty position**:

1. Click an empty button in the sidebar lock section
2. Select a glyph in the glyph picker
3. The glyph immediately appears in the corresponding grid position

**Locked position**:

- **Regular click**: Opens glyph picker to replace with a new glyph
- **Option + click**: Clears the lock at that position

#### 2. Drag and Drop Operations

**From grid to lock button**:

| Modifier | Effect | Description |
|----------|--------|-------------|
| None | Move | Set the glyph from grid to lock position |
| Option | Copy | Copy glyph to lock position, original position unchanged |

**Between lock buttons**:

- Move or swap glyphs between different lock positions

**Visual feedback**:

- Valid drop targets highlight
- Invalid targets show spring-back effect on release
- Press Esc to cancel drag

#### 3. Context Menu

Right-click on a grid position:

- **Glyph info**: Shows character, Unicode encoding, and Nice Name
- **Lock to this position**: Lock that glyph to the corresponding position
- **Select lock glyph**: Open glyph picker
- **Clear lock at this position**: Remove the lock

### Lock Feature Toggle

There's a padlock button in the center of the sidebar lock section:

| State | Icon | Description | Tooltip |
|-------|------|-------------|---------|
| Locked | Padlock closed | Lock feature enabled, grid shows locked glyphs | Click to unlock |
| Unlocked | Padlock open | Lock feature disabled, but lock data preserved | Click to lock |

**Important**:

- When unlocked, lock glyph data is **not** deleted, just temporarily hidden
- Locking again immediately restores all locked glyphs

### Clearing Lock Glyphs

#### Clear Single Position

- Option + click on a lock button
- Context menu -> Clear lock at this position

#### Clear All Lock Glyphs

Click the trash icon on the right side of the lock section title bar to remove all position locks at once.

### Data Storage

Lock glyph data is stored in the font file (`GSFont.userData`) with these characteristics:

- **Saved with file**: After closing Glyphs.app and reopening, lock settings are preserved
- **Cross-device sync**: When sending a .glyphs file to others, lock settings are included
- **Version control friendly**: Lock data is recorded in Git commit history
- **Font file specific**: Different font files have separate lock settings

---

## Drag and Drop Operations

NineBoxView Pro supports various drag and drop operations for quickly setting reference and lock glyphs.

### Drag Sources

| Source | Supported Drag Content |
|--------|----------------------|
| Grid position | The glyph displayed at that position |
| Lock glyph button | The glyph locked at that position |

### Drop Targets and Effects

#### 1. Drop to Reference Glyph Input Field

**Effect**: Append the glyph at the cursor position in the input field

- **Glyphs with Unicode**: Insert the character directly (e.g., "永")
- **Glyphs without Unicode**: Insert in `/glyphname` format (e.g., `/notdef`)

```text
Input field before: a b | c (cursor after b)
Drag "永" to input field
Input field after: a b 永 c

Drag glyph without Unicode (e.g., notdef)
Input field after: a b /notdef c
```

**Applicable sources**:

- Grid: Any position
- Lock glyph button: Locked positions

#### 2. Drop to Lock Glyph Button

**Effect**: Set or swap lock glyphs

| Modifier | Effect | Description |
|----------|--------|-------------|
| None | Move/Swap | From grid: original position becomes empty<br>Between buttons: positions swapped |
| Option | Copy | Copy glyph to target position, source unchanged |

**Applicable sources**:

- Grid: Any position (except position 4, center)
- Lock glyph button: Locked positions

#### 3. Drop to Other Areas in Glyphs

> **Note**: Drag and drop functionality works only within Glyphs.app. Dragging to other applications has no effect.

**Drag from the blank area around the grid**:

Opens a new edit tab in Glyphs.app showing the complete grid arrangement

**Drag from the grid**:

Inserts the source glyph at the cursor position in the current Glyphs edit tab

**Applicable sources**:

- Grid: Any position
- Blank area around the grid

### Drag Visual Feedback

The system provides clear visual feedback during dragging:

- **Drag hint**: Shows source glyph icon
- **Valid target highlight**: Target area highlights when dragging over a valid drop target
- **Drop result**:
  - Valid target: Operation completes on release
  - Invalid target: Spring-back effect on release
- **Cancel drag**: Press Esc to cancel the drag operation

---

## Context Menu

> **Note**: The context menu only triggers within the grid cell area, not in the surrounding blank area.

### Grid Area Context Menu

Right-clicking on a grid position (except center) shows a quick actions menu:

| Menu Item | Enabled When | Function |
|-----------|--------------|----------|
| **Glyph Info**<br>(e.g., `uni6C38 (永 \| 6C38)`) | Position has a glyph | Shows Nice Name, character, and Unicode encoding |
| **Lock "永" to This Position** | Position not locked | Quickly lock that glyph to the corresponding position |
| **Glyph Picker...** | Any position | Open glyph picker to set lock glyph |
| **Clear Lock at This Position** | Position is locked | Remove lock glyph setting |

### Reference Glyph Input Field Context Menu

Right-clicking in the reference glyph input field shows a text editing menu:

| Menu Item | Function |
|-----------|----------|
| **Glyph Picker...** | Open glyph picker, insert selected glyph at cursor position |
| **Insert at Cursor** | Insert selected glyph at the cursor position in current Glyphs edit tab |
| **Open in New Tab** | Open a new edit tab in Glyphs.app |
| **Help** | Open NineBoxView Pro user handbook (this document) |
| **Send Feedback...** | Open GitHub Issues page to submit feedback |

---

## Light Table Integration

### Feature Description

NineBoxView Pro integrates with Glyphs.app's [Light Table](https://formkunft.com/light-table/) plugin, letting you compare different glyph design versions directly in the nine-box grid.

### Prerequisites

**Light Table plugin must be installed**

Light Table is a separate Glyphs.app plugin that needs to be installed independently. If you haven't installed it, you can download it from the Glyphs Plugin Manager or the official website.

### Usage

1. **Activate Light Table Tool**
   Click the Light Table tool icon in the Glyphs.app toolbar

2. **Set Comparison Version**
   Select the comparison version in the Light Table settings panel

3. **Hold Shift Key**
   While holding Shift, the grid switches to display the comparison version glyphs

4. **Release Shift Key**
   When Shift is released, the grid returns to displaying the current version

> **Note**: The NineBoxView window doesn't need to be in focus. The grid updates instantly whenever the Shift key state changes.

### Visual Presentation

- **Normal state (Shift not pressed)**: Shows current version glyphs
- **Holding Shift**: Shows comparison version glyphs
- **Comparison method**: Quickly toggle between versions by pressing/releasing Shift to observe differences

### Graceful Degradation

If you don't have Light Table plugin installed:

- NineBoxView Pro automatically detects and silently disables the integration feature
- Shift key has no effect
- All other features work normally
- No error messages or warnings displayed

**Design philosophy**: Light Table is an advanced feature; not having it installed doesn't affect NineBoxView Pro's core user experience.

---

## FAQ (Frequently Asked Questions)

### 1. Why do some entered glyphs have a red underline?

**Reason**: That glyph doesn't exist in the current font file. The system marks it with a red underline (similar to spell-check style).

**Solutions**:

- Check if the glyph name or Unicode encoding is correct
- Confirm the glyph has been created in the font
- Glyphs with red underlines remain in the input field for later use when the font is updated

**Example**:

```text
Input: a b c notdef 永
If the font doesn't have "notdef", it will appear with red underline marking
```

---

### 2. Why can't the center position (position 4) be locked?

**Reason**: Position 4 is the core position of the grid, designed to always show the glyph you're currently editing.

**Design philosophy**:

- The purpose of the grid is to preview the combination of the "editing glyph" with "surrounding glyphs"
- The center position must be the editing glyph to observe its relationship with the surrounding 8 positions
- Allowing the center position to be locked would violate this core design

**Alternative**:
If you want to test specific glyph combinations:

1. Set that glyph as the editing glyph (automatically shows in center)
2. Lock other glyphs to the surrounding 8 positions

---

### 3. What's the difference between Reference Glyphs and Lock Glyphs?

| Comparison | Reference Glyphs | Lock Glyphs |
|------------|------------------|-------------|
| **Display position** | Randomly distributed to unlocked empty positions | Fixed at specified position |
| **Arrangement** | Re-randomized on grid click or input update | Position unchanged until manually changed |
| **Priority** | Low (covered by locked glyphs) | High (takes priority over reference glyphs) |
| **Use case** | Quickly test many glyph combinations<br>Observe general combination effects | Test specific glyph combinations<br>Check spacing issues in fixed arrangements |
| **Data storage** | Stored in font file (`GSFont.userData`) | Stored in font file (`GSFont.userData`) |

**Practical recommendations**:

- **Initial exploration**: Use reference glyphs feature to let the system automatically generate various combinations
- **Precise adjustment**: After finding problem combinations, use lock glyphs to fix specific glyphs and focus on adjustments

---

### 4. Where are Reference Glyphs and Lock Glyphs data stored?

**Storage location**: In the font file's `GSFont.userData` dictionary

**Key names**:

| Data Type | Key Name |
|-----------|----------|
| Reference glyph input | `com.YinTzuYuan.NineBoxView.ReferenceInput` |
| Lock glyph settings | `com.YinTzuYuan.NineBoxView.LockedGlyphs` |

**Characteristics**:

**Saved with file**

```text
Save font file -> Reference and lock glyph settings saved together
Close Glyphs.app -> Settings preserved
Reopen file -> Settings automatically loaded
```

**Cross-device/person transfer**

```text
Send .glyphs file to colleague
↓
Colleague opens file and activates NineBoxView Pro
↓
Reference and lock glyph settings appear intact (no need to reconfigure)
```

**Version control integration**

```text
Commit to Git -> Settings recorded
Switch branches -> Settings change with branch
```

**Notes**:

- Different font files have separate independent settings
- If a locked glyph is deleted or renamed in the font, that lock position will show as invalid

---

### 5. How do I use the Light Table comparison feature?

**Step-by-step instructions**:

**Step 1: Install Light Table plugin**
```
Glyphs -> Preferences -> Plugin Manager
-> Search "Light Table"
-> Install
```

**Step 2: Activate Light Table tool**

```text
Click the Light Table tool icon in Glyphs.app toolbar
```

**Step 3: Set comparison source**

```text
Light Table panel -> Select comparison version
```

**Step 4: Use in NineBoxView Pro**

```text
Open NineBoxView Pro window (doesn't need focus)
↓
Hold Shift key -> Grid shows comparison version
↓
Release Shift key -> Grid shows current version
```

> Quickly press/release Shift to compare differences between two versions.

**If Light Table is not installed**:

- NineBoxView Pro automatically detects and disables the integration feature
- All other features work normally
- No error messages displayed

---

### 6. Which versions are supported?

**System requirements**:

| Item | Minimum Requirement |
|------|---------------------|
| **macOS** | 15 Sequoia or later |
| **Glyphs.app** | Glyphs 3 (tested with: 3.4.1) |

**Compatibility notes**:

- Supports macOS dark mode automatic switching
- Supports Retina displays
- Supports multiple language interfaces (Traditional Chinese, English, Simplified Chinese, Japanese, Korean)

**Recommended environment**:

- macOS 15 Sequoia or later
- Glyphs 3 latest version

---

### 7. How do I adjust sidebar position and width?

**Adjust width**:
Move the cursor to the outer edge of the sidebar. When the cursor changes to a resize cursor, hold and drag left or right.

**Switch docking position**:
Hold the sidebar top title bar, drag to the left or right edge of the main window, and the system will automatically dock it.

**Save settings**:

- Width and docking position are automatically saved to `NSUserDefaults`
- After closing the window and reopening, the sidebar returns to the previous settings

---

### 8. Why is dragging sometimes a move and sometimes a copy?

**Rules**:

| Operation | Effect | Cursor Hint |
|-----------|--------|-------------|
| Direct drag | Move/Swap | No special indicator |
| Option + drag | Copy | Green + sign appears next to cursor |

**Detailed behavior**:

**Direct drag (move)**:

| Source Position State | Target Position | Effect |
|-----------------------|-----------------|--------|
| Locked glyph | Different position | Source becomes unlocked, target shows the glyph |
| Locked glyph | Same position | No change |
| Non-locked glyph | Different position | Source unchanged, target shows the glyph |
| Non-locked glyph | Same position | Source becomes a locked glyph |
| Lock button | Another lock button | Two positions' glyphs are swapped |

**Option + drag (copy)**:

Regardless of source state, target position shows the glyph, source remains unchanged.

**Practical tips**:

- **Move locked glyph**: Directly drag a locked position to a new position
- **Lock current glyph**: Directly drag a non-locked position to the same position's lock button
- **Preserve original state**: Hold Option while dragging

---

### 9. Can I use Reference Glyphs and Lock Glyphs simultaneously?

**Yes! This is the recommended usage.**

**How it works**:

1. Locked glyphs display first at their specified positions
2. Reference glyphs automatically fill remaining empty positions (positions not locked)

**Practical example**:

```
Settings:
- Lock glyphs: Position 0 = "n", Position 2 = "o"
- Reference glyphs: a b c d e f

Grid display (possible arrangement):
+-----+-----+-----+
|  d  |  a  |  f  |  <- Positions 6, 7, 8 (reference glyphs random)
+-----+-----+-----+
|  b  | [永] |  c  |  <- Position 3 (ref random), 4 (editing glyph), 5 (ref random)
+-----+-----+-----+
| [n] |  e  | [o] |  <- Position 0 (locked n), 1 (ref random), 2 (locked o)
+-----+-----+-----+

Click grid to re-randomize, reference glyph positions change, but locked glyphs stay:
+-----+-----+-----+
|  c  |  f  |  a  |
+-----+-----+-----+
|  d  | [永] |  e  |
+-----+-----+-----+
| [n] |  b  | [o] |  <- Locked glyphs fixed at positions 0 and 2
+-----+-----+-----+
```

**Use cases**:
- Test a specific glyph with multiple combinations (e.g., lock "n" and "o", observe effects of different middle glyphs)
- Fix left/right neighbors, randomly vary top/bottom glyphs

---

### 10. How do I quickly clear all settings and start over?

**Clear reference glyphs**:
Click the trash icon on the right side of the reference glyph input field.

**Clear all lock glyphs**:
Click the trash icon on the right side of the lock section title bar.

**Reset window settings** (advanced):
If you need to reset sidebar width, docking position, and other settings, run this in the Glyphs Macro panel:

```python
import subprocess

# All adjustable NineBoxView Pro settings (default values in parentheses after clearing)
keys = [
    "NineBoxSidebarWidth",           # Sidebar width (default: 200 pixels)
    "NineBoxSidebarAttachedToRight", # Sidebar docking position (default: right)
    "NineBoxSidebarVisible",         # Sidebar visibility (default: visible)
    "NineBoxReferenceEnabled",       # Display glyphs toggle (default: visible)
    "NineBoxLockEnabled",            # Lock feature state (default: enabled)
    "NineBoxLockSectionCollapsed",   # Lock section collapsed (default: expanded)
    "NineBoxDarkMode",               # Dark mode (default: light)
]

for key in keys:
    subprocess.run(["defaults", "delete", "com.GeorgSeifert.Glyphs3", key])
print("NineBoxView window settings have been reset. Please restart Glyphs.app")
```

**Reset font-specific settings**:
Reference and lock glyph settings are stored in the font file and cannot be cleared via system settings. To reset:

1. Manually clear the reference glyph input field
2. Manually click "Clear All" to remove all lock glyphs
3. Save the font file

---

## Contact and Support

### User Documentation

Online documentation: [NineBoxView Pro Official Website](#)

### Send Feedback

If you encounter issues or have feature suggestions while using the plugin, feel free to contact us through:

- **Email**: yintzuyuan@erikyin.net
- **GitHub Issues**: [NineBoxView-Pro Issues](https://github.com/yintzuyuan/NineBoxView-Pro/issues)

### About the Author

- **Developer**: TzuYuan Yin
- **Website**: https://erikyin.net
- **Copyright**: Copyright 2025 TzuYuan Yin. All rights reserved.

---

**Version**: NineBoxView Pro v1.0
**Last Updated**: 2025-12-01
