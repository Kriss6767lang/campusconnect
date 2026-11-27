# CampusConnect — Design System

## Palette (Instagram dark)
- `--bg`:       #000000                      page background
- `--surface`:  rgba(255,255,255,0.03)       cards (over black)
- `--line`:     #262626                      borders
- `--text`:     #f5f5f5                      primary text
- `--muted`:    #a8a8a8                      secondary text
- `--dim`:      #737373                      tertiary text / meta
- `--tint`:     #0095f6                      focus ring only

## Hard rules
- No filled white buttons — every button is transparent (ghost).
- No colored accents except the focus ring.
- No gradients, no glow shadows, no emoji.
- Surfaces = subtle white overlay + hairline border. Nothing else.
- Icons: Lucide, 16px stroke, inline with labels.
- Radius: 6px for inputs/buttons, 12px for cards.
- One font: Inter. Weights 400/500/600 only.

## Buttons
- `.btn-ghost`        transparent bg, #363636 border
- `.btn-ghost-strong` white/0.03 bg, #4a4a4a border  (primary action only)

## Pills
- `.pill-urgent`      white/0.08 bg, #363636 border, light text
- `.pill-default`     transparent, #262626 border, muted text

## Layout
- Sidebar: 240px fixed, #262626 right border
- Topbar:  56px, sticky, bottom border
- Content: max-width 1100px, padding 32px