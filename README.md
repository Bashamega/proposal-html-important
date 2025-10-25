# CSS Important Attribute Demo

This project demonstrates a proposed HTML feature: the `important` attribute on `<link>` tags for stylesheets.

## File Structure

- **css-important-demo.html** - Main demo page showing how the proposed `important` attribute would work
- **base-theme.css** - Base theme styles (loaded first, normal priority)
- **important-overrides.css** - Custom styles with `important` attribute (overrides base theme)
- **solarized-theme.css** - Solarized theme styles with `important="1"` attribute (highest priority)

## How It Works

The demo shows how stylesheets would be prioritized when the `important` attribute is implemented:

1. **base-theme.css** - Base styles (normal priority)
2. **important-overrides.css** - Custom overrides with `important` attribute
3. **solarized-theme.css** - Solarized theme with `important="1"` attribute (highest priority)

