# MSV Brand Design Tokens for Time Audit Reports

## Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `--msv-gold` | `#D9AA2C` | Primary accent, W13/current data, headings |
| `--msv-dark` | `#070F18` | Page background |
| `--msv-grey` | `#4D5D71` | Secondary text, W12/prior data, borders |
| `--msv-light` | `#D3DAE3` | Body text |
| `--msv-white` | `#FFFFFF` | Emphasis text, card headings |

### Sector / Category Colors

| Color | Hex | Light variant | Usage in time audit |
|-------|-----|--------------|-------------------|
| Space | `#00A03D` | `#0ED75B` | Ecosystem category |
| Decarb | `#DB2F8B` | `#F971B9` | Fundraising/LP category |
| Intel | `#2522D5` | `#7573FF` | Dealflow category |
| Feed | `#F6740B` | `#FFBD61` | Portfolio accent |
| Health | `#0088B1` | `#19B3DA` | Email / reading |
| Industrial | `#C00034` | `#F36365` | Warning / alert |

## Typography

| Element | Font | Weight | Size |
|---------|------|--------|------|
| Page title | Spline Sans | 700 | 28px |
| Section heading | Spline Sans | 600 | 16px |
| Sub-heading | Spline Sans | 600 | 12px, uppercase |
| Body text | Roboto | 300-400 | 13px |
| Note text | Roboto | 300 | 12px |
| Label text | Spline Sans | 600 | 10px, uppercase |
| Hero number | Spline Sans | 700 | 28px |

Google Fonts import:
```
@import url('https://fonts.googleapis.com/css2?family=Spline+Sans:wght@400;600;700&family=Roboto:wght@300;400;500&display=swap');
```

## Layout Rules

- Dark background (`--msv-dark`) for all pages
- Cards: `background: rgba(77,93,113,.12)`, `border: 1px solid rgba(77,93,113,.3)`, `border-radius: 8px`
- Gold rule under header (`2px solid var(--gold)`)
- MSV mark: Spline Sans 600, 10px uppercase, gold, letter-spacing 2px
- Max width: 960px centered
- Padding: 32px body padding

## Insight Boxes

- Normal: gold left border (3px), gold-tinted background `rgba(217,170,44,.08)`
- Warning: red left border (3px), red-tinted background `rgba(243,99,101,.06)`
- Label: Spline Sans 600, 11px uppercase, matching border color
- Text: Roboto 13px, `--msv-light`

## Chart Styles

### Horizontal Stacked Bars
- Height: 36-44px
- Border radius: 6px
- Segment labels: Spline Sans 600, 10-11px
- Use dark text on light segments, light text on dark segments

### Donut Charts
- Outer radius: 80px, inner radius: 50px (for 200x200 viewbox)
- Stroke between segments: 2px `--msv-dark`
- Center text: Spline Sans 700, 18px white (total hours)

### Company Rows
- Dot (8px circle) + name + dual bar + hours + delta
- Bar height: 8px, border-radius 4px
- Gold bar = current week, grey bar = prior week

## Week Labels

Small pill badges to distinguish weeks:
- W13 (current): gold-tinted background `rgba(217,170,44,.2)`, gold text
- W12 (prior): grey-tinted background `rgba(77,93,113,.3)`, light text
- Font: Spline Sans 600, 10px uppercase

## PDF Adaptation

When generating PDF via reportlab:
- Use Helvetica as fallback for Spline Sans (not available in reportlab)
- Use Helvetica as fallback for Roboto
- Dark background: fill entire page with `--msv-dark`
- Draw all elements with canvas methods (roundRect, line, drawString)
- Keep same color tokens and sizing ratios
