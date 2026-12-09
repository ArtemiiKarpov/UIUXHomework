# Project brief, problem statement and directions

Evidence labels: **research** (homework 2), **audit** (homework 3), **professional rule**, **assumption**.

## Project brief

| Element | Content | Source |
| --- | --- | --- |
| Problem area | Buying the ingredients of one planned meal when you have a food allergy | research: P1, P2, P4 |
| Target user | An adult with a food allergy - or someone buying for them - who cooks a specific recipe and can choose between the 2-3 nearest stores on the way home, with little time. Not the routine shopper who always uses one store (P3) | research: P1, P2, P4; counterexample P3 |
| Primary task | Before leaving home, find out which nearby store has a safe version of every ingredient of the recipe - the exact pack - and choose where to go | research: P1, P2 (insight 1) |
| Current situation | Checks the store's website or calls the store before leaving; reads the label at the shelf anyway; changes the meal or goes to a second store if the pack is wrong | research: P1, P2, P3, P4 |
| Organizational goal | Operator: people use the service before every shopping trip. Partner stores: customers with allergies buy their whole basket there; fewer complaints about unexpected allergens | assumption |
| Constraints | Stock data at best daily; producers change recipes; the package label is the legally binding source (EU Regulation 1169/2011); no medical advice. The label record of a pack and the stock report of a store come from different sources, with different update times, and either can be missing | professional rule / assumption; audit A1 (stock shown without branch or time) |
| Research questions | Is the store choice really the main obstacle? How do users treat "may contain traces"? Which data source do they trust? | from homework 2 |
| Success criterion | Given a five-ingredient recipe and their allergen, the participant chooses a nearby store and a safe product for every ingredient within 5 minutes without outside help, and can say what the label information shows, what they still have to check in the store, and how fresh the stock information is. If the label data of a product is missing, the participant leaves that item unresolved instead of treating it as safe | homework 1, refined: the app can only show what the label lists, so "why it is safe" became "what the label shows and what to check" |
| Exclusions | Ordering and payment, delivery, restaurant menus, medical advice, recipe recommendations, store owner and admin interfaces, barcode scanning, promises of real-time stock, claims that a product is free of cross-contact, automatic substitutions | decision |

## Stakeholders

| Stakeholder | Goal / interest | Effect on the project | Open question |
| --- | --- | --- | --- |
| Shopper with a food allergy (target user) | Safe ingredients in one trip, without risk | The main task | Which step costs them the most time today? |
| Family member who shops for someone with an allergy (secondary actor) | Not to make a mistake on someone else's behalf | Uses the same task with less knowledge of the allergens | Do they need more explanation than the primary user? |
| Grocery store / chain | More customers, fewer complaints | Provides stock and product data | Can they share stock data at least daily? |
| Food producer / product-data provider | Correct presentation of their product | Source of ingredient and allergen data; must identify the exact pack and its original label text | How fast do recipe changes reach the data? |
| Service operator | A service people trust before every trip | Must keep uncertainty visible in the ranking, the product details and the saved list; its worst failure is showing missing data as a match | Who is responsible when label data is wrong? |
| Allergy association / dietitian | Safe, correct advice | Can review the wording of warnings | Which wording of "may contain" do they recommend? |

```mermaid
quadrantChart
    title Stakeholders (power and interest, estimated)
    x-axis Low interest --> High interest
    y-axis Low power --> High power
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    Grocery chain: [0.55, 0.85]
    Food producer: [0.3, 0.7]
    Shopper with allergy: [0.9, 0.35]
    Family member: [0.7, 0.2]
    Allergy association: [0.5, 0.45]
```

## User story

> As a shopper with a food allergy who cooks at home, I want to know before I leave which nearby store has a safe version of every ingredient I need, so that I can buy everything in one trip without reading every label in the aisle.

**Acceptance criterion:** Given that the shopper has set their allergens and entered the ingredients of a recipe, when they compare the nearby stores, then they see for each store how many ingredients are available in a safe version, which ones are missing, and how old the stock information is.

**Acceptance criterion 2 (missing data):** Given that one product has no label data, when the shopper opens the store, then that item is shown as unresolved ("Label information unavailable for this pack"), is not counted as safe, and stays marked in the saved list.

## Problem statement

> The problem of shoppers with a food allergy who cook at home is that they cannot tell before the trip which nearby store carries a safe version of each ingredient, which leads to reading every label in the aisle, extra trips or dropped recipes, and sometimes buying something risky.

Evidence: insight 1 of homework 2 (P1, P2: the exact pack and the store's shelf are two questions) and audit A1 (stock shown without store or time). Check: no solution in it, one task, does not exclude good solutions.

## How Might We questions

1. How might we let shoppers know before leaving home where they can get every ingredient in a safe version?
2. How might we make it clear, at the moment of decision, how reliable and how fresh the product information is?
3. How might we help when a safe version of an ingredient is not available nearby?
4. How might we make "may contain traces" warnings understandable for each shopper's own situation?

## Ideas (one idea, one sticky)

| # | Idea | HMW | What it does, for whom, when |
| --- | --- | --- | --- |
| 1 | Store comparison by recipe | 1 | Before the trip: shows for each nearby store how many recipe ingredients are available in a safe version |
| 2 | Personal allergen profile | 1, 4 | Set once: allergens and how strictly to treat "may contain traces" |
| 3 | Freshness label | 2 | Next to every result: when stock and ingredient data were last updated, and from where |
| 4 | Safe substitute suggestion | 3 | When an ingredient is missing: a safe alternative product or ingredient in the same store |
| 5 | Two-store route | 3 | When no store has everything: the shortest combination of two stores |
| 6 | Recipe-change alert | 2 | Warns when a product the user bought before has changed its ingredients |
| 7 | Shared list with family | 1 | A family member can shop safely from the list made by the person with the allergy |
| 8 | "Ask the store" button | 2, 3 | Calls or messages the store to confirm a product is on the shelf |
| 9 | In-store checklist | 4 | A list for the aisle: the chosen product, its photo, and "check the label" reminders |
| 10 | Community-confirmed products | 2 | Other shoppers with the same allergen confirm a product label |

## Prioritization matrix

Impact: how much of the user's problem it solves (evidence: insight from homework 2). Feasibility: how realistic within one semester's prototype. Positions are a first estimate; justify them on the board.

```mermaid
quadrantChart
    title Impact and feasibility (first estimate)
    x-axis Hard to implement --> Easy to implement
    y-axis Low impact --> High impact
    quadrant-1 Do this first
    quadrant-2 Design and test it
    quadrant-3 Later or never
    quadrant-4 Quick wins
    Store comparison: [0.7, 0.9]
    Allergen profile: [0.85, 0.75]
    Freshness label: [0.8, 0.7]
    Substitute suggestion: [0.45, 0.65]
    Two-store route: [0.3, 0.55]
    Recipe-change alert: [0.2, 0.6]
    Shared family list: [0.5, 0.35]
    Ask the store: [0.75, 0.3]
    In-store checklist: [0.65, 0.45]
    Community confirmation: [0.15, 0.4]
```