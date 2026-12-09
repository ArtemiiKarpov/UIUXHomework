# Usability and accessibility audit

## Examined service and task

- **Service:** the public product page of an online grocery shop, [London Basket - Tesco Classic Green Pesto 190 g](https://thelondonbasket.com/products/tesco-classic-green-pesto-190g). The shop ships British groceries and has no local branches, so it is a comparator for **product information**, not for local stock.
- **For whom:** a shopper with a nut allergy who needs one ingredient of tonight's recipe (basil pesto).
- **Examined task (one task only):** "Find out whether this pesto lists cashew or other nuts, whether there is a separate precautionary warning, and what the availability message means."

## How the audit was done

1. Walked through the task once and took screenshots of the product area and the ingredient panel.
2. Numbered every finding on the screenshots (A1-A6): [product area](evidence/product-annotated.png), [ingredient panel](evidence/ingredients-annotated.png). Originals: [product.png](evidence/product.png), [ingredients.png](evidence/ingredients.png).
3. Keyboard check by hand: Tab and Shift+Tab from the top of the page, counting the focus stops until the ingredients.
4. Contrast check: computed CSS color of the warning text, alpha composited over the white background, ratio by the WCAG relative luminance formula.

![Product area with findings A1 and A6](evidence/product-annotated.png)

![Ingredient panel with findings A2-A5](evidence/ingredients-annotated.png)

## Findings

Six findings; A5 and A6 are about accessibility (A5 measured, A6 checked with the keyboard). Observation = what is visible, not an opinion.

| # | Screen | Observation | Principle (heuristic / WCAG / deceptive pattern) | Consequence for the persona | Improvement direction | Severity |
| --- | --- | --- | --- | --- | --- | --- |
| A1 | Product area | The title names the exact pack (190 g). "In stock" stands next to the price, without a branch or an update time. | Visibility of system status | Delivery stock cannot answer "is it on the shelf of my store tonight?"; the shopper may read it as certain availability | Name the branch and the time of every stock report; show the exact pack in every view | medium - misleads, but the shopper is not harmed by it directly |
| A2 | Below the product area | With the page scrolled to the top, a "bought together" bundle offer starts at about 930 px, the ingredients heading only at about 1,412 px. | Aesthetic and minimalist design; information hierarchy | The deciding information comes after an upsell; on a phone even further down | A visible link "Ingredients and allergens" next to the pack name | medium - costs time on every product |
| A3 | Ingredient panel | The note says "Allergens are shown in **bold**", but "Cashew Nuts (5%)" in the ingredient list is plain text, without emphasis markup. Only the word "bold" in the note is bold. | Consistency and standards; WCAG 1.3.1 Info and Relationships | Following the page's own instruction, the shopper does not find the allergen and may conclude that there is none | Keep the emphasis of declared allergens, and add a text summary ("Contains: milk, egg, cashew nuts") | high - can lead to buying a product with the allergen |
| A4 | Ingredient panel | The precautionary warning ("May contain peanuts and other nuts") and the instruction about bold type share one small paragraph under the list. | Recognition rather than recall; error prevention | A shopper scanning the ingredients can miss that there is a second, different kind of risk | Separate labels for "Contains" (declared) and "May contain" (precautionary), with the original wording | high - the precaution is the information a strict shopper needs |
| A5 | Ingredient panel | The warning paragraph is 12 px, color rgba(12, 31, 61, 0.6) on white; composited ≈ RGB(109, 121, 139), contrast **4.43:1**. | WCAG 1.4.3 Contrast (Minimum), AA requires 4.5:1 for normal text | The least visible text on the page carries the most consequential information | Darken the warning text (e.g. full opacity, ≥ 7:1) and use at least 14 px | medium - fails AA by a small margin, but on critical content |
| A6 | Header, product area | Keyboard: the first ten Tab stops go through the header; stops 16 and 17 reach "Add to cart" and "Buy now"; no shortcut to the ingredients among the first 21 stops. The ingredients have a real level-2 heading. | WCAG 2.4.1 Bypass Blocks; keyboard navigation cost | Screen-reader users can jump by heading, but a keyboard user tabbing through controls has no direct route to the ingredients | A focusable "Jump to ingredients" link near the title; return focus to it after closing details | low - scoped observation, not a sitewide conformance verdict |

### Deceptive pattern

No deceptive pattern was found in the examined task. The bundle offer before the ingredients (A2) is a hierarchy problem; its placement alone does not make it a deceptive pattern, because nothing is preselected or hidden in the price.

## State list of the examined task

| State | Found? | Quality / what is missing |
| --- | --- | --- |
| Normal | yes | Title, price, ingredient text and availability rendered |
| Loading | yes | The recommendation areas show loading copy |
| Empty (no stock) | no | Not on the examined path |
| Error | no | Not on the examined path |
| Success | no | No purchase was made |
| Disabled | yes | The decrease-quantity button is disabled at the minimum (1) |

## Persona update

New need: the shopper must be able to find the exact allergen wording **without relying on type weight or color** (A3, A5), and must see declared ingredients and precautionary warnings as two different things (A4). The persona of homework 2 gets the line: "Reads the 'may contain' wording separately from the ingredient list; does not trust a page that hides it."

## Usability and accessibility risks for my own project

These follow from the main task of the project (finding safe versions of recipe ingredients in nearby stores), from the principles of chapter 3 and from the findings above.

| # | Risk | Principle | Preventive direction |
| --- | --- | --- | --- |
| 1 | "Safe" and "not safe" are shown only with green and red. Color-blind users, or anyone in bad store lighting, cannot tell them apart, and a wrong reading can mean an allergic reaction. | WCAG 1.4.1 Use of Color; error prevention | Always show status with text and an icon ("Contains nuts", "May contain traces of nuts", "No nuts listed"), color only as an extra signal (A3). |
| 2 | Stock and product data can be a day old or outdated after a recipe change, but the interface shows it as if it were certain. The user trusts it and skips the label. | Visibility of system status; error prevention | Show the branch, the age and the source of the data next to every result ("Corner Market · stock reported today 06:00"), keep label data and stock data apart, and always remind to check the package label (A1). |
| 3 | The service is used one-handed in a crowded aisle; small targets and small text make the user mistap or misread an ingredient list. | WCAG 2.5.8 Target Size (Minimum); 1.4.4 Resize Text | Touch targets at least 24 × 24 CSS px (comfortably 44 × 44), body text at least 16 px, warnings never smaller or lighter than body text (A5). |
