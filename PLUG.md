---
name: Library/garado/geonotes/PLUG
tags: meta/library
files:
- geonotes.plug.js
---

This library provides Obsidian Map View-like functionality to silverbullet.

## Supported features

- Geonotes (with configurable front matter key)
- Inline geolinks with location autocomplete
- Embedded map view to query and display your geoitems
    - Query support:
        - name
        - path
        - linkedTo
        - linkedFrom

## Geolinks

A geolink is a markdown link with a `geo:` address, anywhere in a page:

```markdown
* [Zoca Pizzeria](geo:25.030572,121.552898) Da'an, thin crust #food | [Website](https://example.com)
```

- The link text is the marker's name; `geo:lat,lng` is its position (an optional third value is an image).
- The rest of the line is the popup's note. `#tags` in it set the marker style (see `markers` below) and are left out of the note.
- Anything after a `|` is left out of the popup entirely, so it can hold other links or private notes.
- Pins come from SilverBullet's index. Pages that were indexed before the plug was installed show no pins until they are edited, or until you run `Space: Reindex`.

## Sample config structure

Set this in your `CONFIG` page:

```lua
config.set("geonote", {
  -- Front matter key used to mark a page as a geonote (default: "location")
  frontMatterLocationKey = "location",

  -- API key for CartoDB's basemap tiles
  -- Get a free key here: https://carto.com/basemaps/apikey/
  cartoApiKey = "your-cartodb-api-key",

  -- Marker appearance rules
  -- See https://github.com/garado/silverbullet-geonotes for more examples
  markers = {
    { tag = "food", icon = "fork-knife", markerColor = "#d08770", shape = "pin" },
    { icon = "map-pin", markerColor = "#bf616a", shape = "pin" },
  },
})
```
