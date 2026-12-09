# Handoff: 04 - Store details - Corner Market

The screen is prepared in Figma with annotations and marked as **Ready for dev** in Dev Mode (if the Figma plan allows it).

## States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Normal | Store header, stock freshness line, five product rows, hidden-product note, label reminder, primary button | Store chosen on 03 |
| Loading | Store header; skeleton rows for the products; button disabled with text "Loading products…" | While product data loads |
| Old stock data | Warning bar under the header: icon + "Stock updated 2 days ago - products may be missing" + "Call the store" link (drawn on "04 - Store details - Big Supermarket") | Stock data older than 24 h |
| Missing ingredient | The row shows "No safe version in this store", the reason and a "See substitutes" link (drawn on "04 - Store details - Green Grocer") | An ingredient has no safe product |
| Package warning | The row shows "Package warning:" followed by the original label wording (e.g. "May contain peanuts and other nuts"); with the user's setting "Treat as not safe" the product is hidden like a "Contains" product | The label record has a precautionary statement |
| Label data missing or pack mismatch | The row shows "? Label information unavailable for this pack"; the item is **not** counted as safe, is marked unresolved, and stays unresolved in the saved list with the same wording | No label record for the exact pack (E5) |
| Error | Message "We could not load the products of this store. Check your connection and try again." + "Try again" button; products already shown keep their dates | Network or server error |
| Save failed | Stay on the screen, keep the selections, message "The list was not saved. Try again." | Saving fails |

## Behavior

- **Product row:** tapping opens the product label data (not in the prototype). The allergen status uses the component Status/Allergen; variant chosen from the user's allergens and their "may contain" setting.
- **Hidden products:** products that contain the user's allergen are not offered; the note "1 product hidden: contains tree nuts" expands to show it with the reason.
- **Primary button "Save list and go":** saves the checklist for this store **on the phone** and opens the ready-to-go screen of the same store; nothing is reserved in the store, and the ready-to-go screen says so; disabled while loading.
- **Back:** returns to 03 with the scroll position kept.

## Accessibility

- Allergen status is text + icon; color is an additional signal only (WCAG 1.4.1).
- Reading order: store name → stock freshness → products → note → button.
- Every product row is one focusable element with the accessible name "Basil pesto, Fresh pesto without nuts 190 g, no peanuts or tree nuts listed".
- Touch targets at least 48 px high; text scales to 200% without overlapping.
- The warning bar is announced by screen readers as a status message; loading and its end are announced once.
- An expandable product row has an accessible name with the item and the pack; after collapsing, focus returns to the same row.
