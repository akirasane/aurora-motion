# Aurora Motion

A minimal dark theme: blue-black depth with teal and violet accents.

- Colors for the editor and workbench
- Matching built-in Markdown preview with subtle animation, shown while this theme is active
- Animations in the preview turn off when your system asks for reduced motion

## Use

Open the command palette, run **Preferences: Color Theme**, and choose **Aurora Motion**.

## Optional settings

The theme does not change your settings. For smoother motion, add these to `settings.json`:

```json
"editor.cursorSmoothCaretAnimation": "on",
"editor.cursorBlinking": "smooth",
"editor.smoothScrolling": true,
"workbench.list.smoothScrolling": true,
"terminal.integrated.smoothScrolling": true
```

The theme pairs well with IBM Plex Mono and IBM Plex Sans Thai, which you install yourself:

```json
"editor.fontFamily": "'IBM Plex Mono', 'IBM Plex Sans Thai', Consolas, monospace"
```
