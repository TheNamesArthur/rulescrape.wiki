## Skins

Rulescrape supports customizable skins to change the look and feel of the GUI. Skins are simple JSON files stored in the `skins/` directory. You can switch between available skins in the GUI by pressing `Ctrl+S`.

### How Skins Work
- Each skin file defines colors, fonts, and layout options for the interface.
- The skin is selected via the GUI or by setting the `skin` option in `user_settings.config`.
- Skins are hot-swappable; changes take effect immediately when cycled in the GUI.

### Creating a Skin
1. Create a new `.json` file in the `skins/` directory (e.g., `modern_blue.json`).
2. Define your preferred colors, fonts, and layout overrides.
3. Example skin file:

```json
{
  "bg_color": "#1a2e1a",
  "fg_color": "#d0ffd0",
  "entry_bg": "#223f22",
  "entry_fg": "#d0ffd0",
  "button_bg": "#2e4e2e",
  "button_fg": "#d0ffd0",
  "highlight_color": "#7fff7f",
  "font_family": "Courier New",
  "font_size": 12,
  "progress_bar_animation": ["#7fff7f", "#d0ffd0", "#2e4e2e"],
  "progress_bar_animation_speed": 80,
  "progress_bar_color": "#7fff7f",
  "layout": {
    "booru_label": {"row": 0, "column": 0, "padx": 8, "pady": 2, "sticky": "e"},
    "booru_var": {"row": 0, "column": 1, "padx": 8, "pady": 2, "sticky": "w"},
    "tag_label": {"row": 1, "column": 0, "padx": 8, "pady": 2, "sticky": "e"},
    "tag_entry": {"row": 1, "column": 1, "padx": 8, "pady": 2, "sticky": "w"},
    "limit_label": {"row": 2, "column": 0, "padx": 8, "pady": 2, "sticky": "e"},
    "limit_entry": {"row": 2, "column": 1, "padx": 8, "pady": 2, "sticky": "w"},
    "anti_ai_checkbox": {"row": 3, "column": 0, "columnspan": 2, "padx": 8, "pady": 4, "sticky": "n"},
    "multithread_checkbox": {"row": 4, "column": 0, "columnspan": 2, "padx": 8, "pady": 2, "sticky": "n"},
    "start_button": {"row": 5, "column": 0, "columnspan": 2, "pady": 8, "sticky": "ew"},
    "progress_bar": {"row": 6, "column": 0, "columnspan": 2, "padx": 8, "pady": 2, "sticky": "ew"},
    "progress_label": {"row": 7, "column": 0, "columnspan": 2, "pady": 2}
  }
}
```

### Skin Options
- `bg_color`: Background color of the window
- `fg_color`: Default text color
- `entry_bg`, `entry_fg`: Entry field background and text color
- `button_bg`, `button_fg`: Button background and text color
- `highlight_color`: Color for active/focused elements
- `font_family`, `font_size`: Font settings for all widgets
- `progress_bar_animation`: List of colors for animated progress bar
- `progress_bar_animation_speed`: Animation speed in milliseconds
- `progress_bar_color`: Default color for progress bar
- `layout`: (Optional) Override widget positions and grid options

> Skins are a great way to personalize your Rulescrape experience. Experiment with colors and layouts to match your style