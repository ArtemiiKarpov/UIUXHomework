# Clickable prototype and first feedback

## Question of the prototype

Can a shopper with a nut allergy choose on their own, before leaving home, a store where every ingredient of a recipe is available without their allergens, even when the nearest store does not have everything? And can they say what the allergen information is based on, what they still have to check in the store, and how fresh the stock information is?

## Start and success

- **Flow starting point:** frame "01 - My allergens", flow name "Main flow".
- **Success state:** "05 - Ready to go - Corner Market" or "05 - Ready to go - Big Supermarket" (all five ingredients safe). Each store has its own ready-to-go frame, so the last screen shows which store the participant chose.
- **The decision points are interactive:** the allergen checkboxes start empty and can be ticked, and all three store cards open their own store. Reaching the end therefore shows the participant's own choice, not the only possible path.

## Connections

| From | Element | Trigger → action | To |
| --- | --- | --- | --- |
| 01 - My allergens | Checkbox (component Wireframe/Checkbox) | On click → Change to | the other variant (ticked / not ticked) |
| 01 - My allergens | Option of "may contain traces" (component Wireframe/May contain traces) | On click → Change to | the other option |
| 01 - My allergens | Button - Save and continue | On click → Navigate (dissolve) | 02 - Shopping list |
| 02 - Shopping list | Field - Add an ingredient | On click → Navigate | 02E - Shopping list - ingredient not recognized |
| 02E - Shopping list - ingredient not recognized | Suggestion - Basil pesto | On click → Navigate | 02 - Shopping list |
| 02 and 02E | Button - Compare nearby stores | On click → Navigate (dissolve) | 03 - Compare stores |
| 03 - Compare stores | Card - Corner Market, Card - Big Supermarket, Card - Green Grocer | On click → Navigate (move in) | 04 - Store details of the same store |
| 04 - Store details (each store) | Button - Save list and go | On click → Navigate (dissolve) | 05 - Ready to go of the same store |
| 05 - Ready to go (each store) | Checkbox of a product | On click → Change to | ticked / not ticked |
| 05 - Ready to go (each store) | Button - Back to start | On click → Navigate | 02 - Shopping list |
| 02, 02E, 03, every 04 and 05 | Back | On click → Back | previous screen |

**Exceptional states reachable in the prototype:** 02E (ingredient not recognized, E1), opened by tapping the ingredient field; old stock data (E4) on "04 - Store details - Big Supermarket"; a missing ingredient on "04 - Store details - Green Grocer".

## Known limitations

Also on the "Notes" page of the Figma file.

- Fixed example data: one recipe, two allergens (peanuts, tree nuts), three invented stores; no real location, stock or product data.
- The allergen checkboxes and the "may contain traces" choice can be changed, but the next screens always show peanuts and tree nuts.
- Typing is not possible: tapping the ingredient field shows a prepared error state.
- "Change", "Remove", "Show all 14 allergens", "See substitutes", "Call the store", the map and "Get directions" are not interactive.
- "03E - no store has everything" is drawn but not reachable, because one store has everything in this data.
- Before each trial: restart the prototype (R) so that the checkboxes are empty, and turn off hotspot hints (add `&hotspot-hints=0` to the prototype link), so that a click on an empty area does not show which elements are clickable.
