---
"muda": patch
---

On Windows, skip the undocumented uxtheme dark mode ordinals on versions older than Windows 10 1809, where they resolve to unrelated functions and could crash the process.
