# Mini design system

## Recurring elements

| Element | Occurs on screens | Times |
| --- | --- | --- |
| Button | 01, 02, 02E, 03E, 04, 05 | 8 |
| Input field | 02, 02E | 2 |
| Checkbox | 01, 05 | 12 |
| Radio button | 01 | 2 |
| Store card | 03, 03 desktop | 6 |
| Allergen status | 04 | 5 |

## Components and variants

| Component set | Properties | Variants |
| --- | --- | --- |
| Button | Type, State | Type = Primary / Secondary; State = Default / Focus / Disabled |
| Input | State | Default / Focus / Filled / Error / Disabled |
| Checkbox | Checked | True / False |
| Radio | Selected | True / False |
| Card/Store | Coverage | All safe / Partly safe |
| Status/Allergen | Status | Safe / May contain / Contains / Unknown |

## Usage rules

- **Button:** Primary for the one main action of a screen, at the bottom; Secondary for an alternative path (e.g. "Combine two stores"). Disabled only together with a text that explains what is missing. Focus shows a 2 px outline.
- **Input:** the label is above the field. Use Error only with a text message that says what to do; never rely on the red border alone.
- **Checkbox:** for independent choices (allergens, checklist). Not for mutually exclusive options.
- **Radio:** for mutually exclusive options ("Treat as not safe" / "Show as a warning"); one option is always preselected.
- **Card/Store:** the whole card is tappable. The first line is the safe count; the stock update time is always shown. "Partly safe" lists the missing ingredients.
- **Status/Allergen:** always icon + text. "May contain" follows the user's setting: shown as a warning or treated as not safe. "Unknown" ("Label information unavailable") when the label data of the exact pack is missing: never green, never counted as safe. Long status texts wrap, they are never truncated.

## Change test

1. Place two Button instances on two different screens (e.g. 04 and 05).
2. Change the corner radius of the main component Button by a visible amount (8 → 16).
3. Check both instances and write down the values before and after, and whether an override or a detached layer stopped the change.
4. Restore the radius. Repeat with a long Status/Allergen text on a 390 px wide screen: it must wrap, not be cut.

| Instance | Before | After | Followed? | Note |
| --- | --- | --- | --- | --- |
| Button on 04 | 8 | 16 | yes | - |
| Button on 05 | 8 | 16 | yes | - |
| Status/Allergen, long text at 390 px | 1 line | 2 lines (wraps) | yes | not truncated |

Both instances followed the main component; no override or detached layer. Radius restored to 8.

**Trade-off:** a text status takes more space than a colored dot, but it stays understandable without color (WCAG 1.4.1) and in bad store lighting; so the text wraps instead of being shortened.
