# Commit / PR title

feat: Add option to choose between two substreams from a list

# PR description

With a single substream, the `substreams` menu button is always a toggle. Only
cameras with two or more substreams get a submenu, where each stream has its own
title and icon and the current stream is selected.

This adds `menu.buttons.substreams.type`:

- `toggle` (default): no change from today.
- `list`: use the same submenu for two streams.

With `list`, the menu button also shows the `icon` of the current stream instead
of changing color. If that camera has no `icon`, or the button has its own, the
button looks as it does today.

```yaml
menu:
  buttons:
    substreams:
      type: list
```

Cameras with more than one substream always use the submenu, as before. Setting
`list` gives their button the icon of the current stream too.

Also documents the `substreams` button, which was missing from the list of
available menu buttons.
