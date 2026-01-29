# UI Hot Reload Samples

This directory contains sample HYUIML files demonstrating the UI Hot Reload system for Argonath mod development.

## Directory Structure

```
config/
└── ui/
    ├── pages/              # Full-screen UI pages
    │   ├── quest-tracker.hyuiml
    │   └── character-selection.hyuiml
    ├── huds/               # HUD overlays
    │   └── dual-hotbar.hyuiml
    └── components/         # Reusable UI components
        └── (future components)
```

## Usage

### 1. Enable Hot Reload in Development

```java
// In your mod's initialization
UnifiedUIManager.getInstance().initDevMode(
    DevModeConfig.development()
);
```

### 2. Create UI Suppliers

```java
// For Pages
Supplier<String> questTrackerHtml = UnifiedUIManager.getInstance()
    .createUISupplier("quest-tracker", "config/ui/pages/quest-tracker.hyuiml");

PageBuilder.pageForPlayer(playerRef)
    .fromHtml(questTrackerHtml.get())
    .addEventListener("btn-add-quest", CustomUIEventBindingType.Activating, ctx -> {
        // Handle button click
    })
    .open(store);

// For HUDs
Supplier<String> hotbarHtml = UnifiedUIManager.getInstance()
    .createUISupplier("dual-hotbar", "config/ui/huds/dual-hotbar.hyuiml");

HudBuilder.forPlayer(playerRef)
    .fromHtml(hotbarHtml.get())
    .build(store);
```

### 3. Reload During Development

Use the in-game command to reload UI files without restarting:

```
/uireload quest-tracker    # Reload specific file
/uireload all              # Reload all files
/uireload list             # List registered page IDs
```

## Sample Files

### Quest Tracker (`pages/quest-tracker.hyuiml`)

A complete quest tracking HUD demonstrating:
- Multi-quest display with categories
- Objective progress tracking
- Waypoint and untrack buttons
- Collapsible interface

### Character Selection (`pages/character-selection.hyuiml`)

A character creation wizard demonstrating:
- Multi-step navigation (Race → Class → Appearance → Name)
- Selection grid with hover states
- Preview panel with stats
- Lord of the Rings themed races

### Dual Hotbar (`huds/dual-hotbar.hyuiml`)

An action bar HUD demonstrating:
- Primary item hotbar (slots 1-9)
- Secondary ability bar (Shift + 1-9)
- Cooldown overlays
- Stack counts
- Resource bars (mana, XP)

## HYUIML Features Used

| Feature | Example |
|---------|---------|
| Layout modes | `layout-mode: Top/Left` |
| Anchoring | `anchor-top: 80`, `anchor-horizontal-center: 0` |
| Flex weights | `flex-weight: 1` |
| Item icons | `class="item-icon" data-hyui-item-id="..."` |
| Tooltips | `data-hyui-tooltiptext="..."` |
| HUD layers | `data-hyui-layer="overlay"` |
| Standard containers | `.page-overlay`, `.container`, `.container-contents` |

## Best Practices

1. **Use meaningful IDs** - All interactive elements should have unique IDs for event binding
2. **Organize by type** - Keep pages, HUDs, and components in separate folders
3. **Document your files** - Add HTML comments explaining purpose and usage
4. **Test reload** - Verify your UI reloads correctly before deploying

## Related Documentation

- [UI Hot Reload System](../../00-Argonath-Specifications/00-Architecture/SF-ARCHITECTURE-010b-ui-hot-reload-system.md)
- [HyUI Documentation](../../00-Argonath-External-Docs/hyui/)
- [UI Framework API](../../00-Argonath-Wiki/docs/api/framework-ui.md)
