# ATT-Search: CurseForge upload sheet

What to type into each CurseForge field, ready to copy and paste. The steps for a first upload and for releasing an update are in `UPLOADING.md` in the wow-addons repo.

Update this sheet with every release: the zip, the display name and the changelog, and rewrite the description so it covers everything in the new version. The release script won't publish until the zip, display name and changelog name the new version.

## A. Project form

**Project name**
```
ATT-Search
```

**Summary**
```
Search bar for the All The Things main list: find anything, see if you have it, and jump or set a waypoint to it.
```

**Main category:** `Achievements`
**Additional categories:** `Plugins` (if there's a `Collections` or `Transmogrification` category, add that too)

**License:** `MIT License`

**Logo / avatar:** `ATT-Search\images\logo-400.png`

**Description** (paste everything between the lines)

---
```markdown
## Find anything in All The Things

ATT-Search adds a search bar to the top of the **All The Things** main list. Type a name or an ID, pick a result, and the list expands to it, scrolls to it and highlights it. No more clicking through layers of headers.

Unofficial companion for All The Things, made with the ATT author's blessing. Not affiliated with the ATT team. **Requires All The Things.**

### Features
- **Results as you type**, each with its icon and where it sits in the list (e.g. Northrend > Borean Tundra > Quests).
- **Search by ID:** type an item, quest, NPC or achievement ID, or narrow it with `item 19019` or `quest:1234`.
- **See what you have:** a green check or red cross for collected, and progress like 5/12 for zones and vendors.
- **Know why something is hidden:** results your ATT settings hide are greyed out and name the filter, e.g. "Horde only (Race filter)".
- **Shift+click** for a waypoint (TomTom or the map pin), or to open an achievement in the Achievements window.
- **Every item searchable,** even ones the game hasn't loaded yet. Names load once and stay saved.
- **Gentle on your game:** it slows down when your frame rate drops, and pauses in combat, boss fights and Mythic+.
- **What's New:** after an update, a window shows what changed.
- **Every game version ATT supports:** Retail, MoP Classic, Cata Classic, Wrath Classic, TBC Classic Anniversary, Classic Era and Forever.

### How to use
1. Open the ATT main list. The search bar sits on its top edge (drag it to move the window).
2. Type 3 or more letters, or an ID.
3. Arrow keys or Tab to move, **Enter** or click to show it in the list, **Shift+Enter** like Shift+click, **Esc** to close.

**/atts <text>** searches right away.

### Good to know
- The cog at the end of the bar sets whether every item and quest name loads up front, and shows what's loading.
- Ready a few seconds after login, and in moments after a /reload.
- A big ATT update may need an ATT-Search update too.

This addon was made with AI.

**Feedback, suggestions, and bug reports are welcome** in the comments or by sending me a message on Discord.
```
---

**Source / Issues links:** leave empty unless you put the code on GitHub.

## B. Upload File form

**File:** `dist\ATT-Search-1.4.4.zip`

**Display name**
```
ATT-Search 1.4.4
```

**Release type:** `Release`

**Game versions:** tick every version listed for each of these (ATT supports them all):
- Retail: `12.1.0`, `12.1.5` and `12.1.7`
- MoP Classic: `5.5.x`
- Cata Classic: `4.4.x`
- Wrath Classic: `3.4.x`
- TBC Classic Anniversary: `2.5.x`
- Classic Era: `1.15.x`
- Forever (`1.60.x`), if CurseForge lists it

**Changelog** (paste only the newest part; paste older parts too if they never went up)
```markdown
1.4.4
- Removed the key binding to avoid a game bug that caused an `ADDON_ACTION_FORBIDDEN` error when scrolling through the Keybindings menu. Use `/atts` or click the search bar instead.

1.4.3
- Updated for Retail patch 12.1.7.

1.4.2
- Fixed: ID searches with a kind prefix like `item 19019` or `#19019` now return faster and show an accurate match count.
- Fixed: typing only spaces in the search bar no longer opens an empty "No matches" dropdown, and clearing saved names lets refused lookups retry right away.
- Fixed: tidying up old saved names after a tree update no longer causes a brief stutter, and the options page avoids combat errors.

1.4.1
- Fixed: late-expansion exact and prefix name matches are no longer dropped when searching broad terms, and exact ID searches take priority.
- Fixed: Shift+clicking an achievement during combat no longer causes a protected-action error, and hidden game values no longer trigger Lua errors while loading names.
- Fixed: the search box text and placeholder now use a larger, easier-to-read font size.

1.4.0
- The What's New window has a **Don't show this after updates** checkbox that stops it opening after updates, for all the addons that use it. Type **/whatsnew** to see the latest changes, or to turn it back on.
- Fixed an error when opening the options during combat ("tried to call the protected function 'OpenSettingsPanel()'"). The options now open as soon as the fight ends.

1.3.1
- Shift+click an achievement (or Shift+Enter) to open it in the game's Achievements window. Other results still get a waypoint, and so do achievements on game versions without an Achievements window (Classic Era, TBC Anniversary).
```

**Related projects:** add as **Required Dependency**:
- `All The Things`
