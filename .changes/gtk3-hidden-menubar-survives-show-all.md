---
"muda": patch
---

On Linux (GTK3), keep the menu bar hidden after `hide_for_gtk_window` when the window is shown later. Previously `show_all()` on the window made the menu bar visible again, while `is_visible_on_gtk_window` kept reporting `false`.
