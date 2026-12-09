# Low-fidelity wireframes

Built from the sitemap and the user flow of [homework 5](../05/information-architecture.md). Black and white, simple shapes, real text, Auto Layout. Example data: allergens peanuts and tree nuts; recipe "Pasta with pesto" with five ingredients; three invented stores, chosen so that the store is a real decision (decision point D4 of the flow): the nearest store does not have everything.

| Store | Safe ingredients | Distance, opening hours | Stock data |
| --- | --- | --- | --- |
| Corner Market | 5 of 5 | 350 m, until 22:00 | updated today 06:00 |
| Big Supermarket | 5 of 5 | 1.2 km, until 21:00 | updated 2 days ago (E4) |
| Green Grocer (nearest) | 4 of 5: no basil pesto without nuts | 200 m, until 20:00 | updated today 06:30 |

## Pages of the Figma file

- **Wireframe:** the screens below, and two components in the left column.
- **Notes:** the flow between the screens, the example data, the annotations and this layout note.

## Screens of the main flow

| Frame | Purpose | Main action |
| --- | --- | --- |
| 01 - My allergens | Set the allergens and the "may contain traces" rule once; the checkboxes start empty | Save and continue |
| 02 - Shopping list | The five ingredients of the recipe; the allergens are summarized at the top | Compare nearby stores |
| 03 - Compare stores (main decision screen) | Three nearby stores as cards, sorted by safe count, then distance: safe count, missing items, distance, opening hours, stock freshness | Tap a store card |
| 04 - Store details - Corner Market, - Big Supermarket, - Green Grocer | One frame per store: the safe product for each ingredient, its allergen status in words, data source; hidden unsafe product | Save list and go |
| 05 - Ready to go - Corner Market, - Big Supermarket, - Green Grocer (confirmation) | Checklist for the chosen store and the label reminder; the store name shows which store was chosen | Get directions |

## Critical states

| Frame | State | From the flow |
| --- | --- | --- |
| 02E - Shopping list - ingredient not recognized | Error: inline message under the field with suggestions ("Did you mean: Basil pesto · Red pesto") | E1 |
| 03E - Compare stores - no store has everything | Empty / partial: explains that no store has all five, shows the best option and the next steps (substitutes, two stores, save for later) | E3 |
| 04 - Store details - Big Supermarket | Old stock data: warning "Stock updated 2 days ago - products may be missing" with "Call the store" | E4 |
| 04 - Store details - Green Grocer | Missing ingredient: the basil pesto row says "No safe version in this store", gives the reason and offers "See substitutes" | E3 for one store |

## Components

| Component | Variants | Used on |
| --- | --- | --- |
| Wireframe/Checkbox | Checked=No, Checked=Yes | 01 allergens, 05 checklist |
| Wireframe/May contain traces | Choice=Not safe, Choice=Warning | 01 |
