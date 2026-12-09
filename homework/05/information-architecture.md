# Information architecture and user flow

Main task (from the brief of homework 4): **before leaving home, find out which nearby store has a safe version of every ingredient of a recipe, and choose where to go.** Everything below serves this task; functions outside it are not drawn.

## Content inventory

In order of importance for the main task. These are also the cards of the card sort.

| # | Content or function | Why the main task needs it |
| --- | --- | --- |
| 1 | List of ingredients for the recipe | The input of the comparison |
| 2 | My allergens | Decides what "safe" means for this user |
| 3 | "May contain traces" setting (treat as unsafe / show as warning) | Personal risk tolerance |
| 4 | Nearby stores with the number of safe ingredients ("4 of 5 safe") | The main decision |
| 5 | Distance and opening hours of each store | Second decision factor |
| 6 | Missing ingredients per store | Shows what the user would not get |
| 7 | Freshness of stock data ("Updated today 06:00") | Trust and error prevention |
| 8 | Safe product for each ingredient in the chosen store | What to pick from the shelf |
| 9 | Allergen status of a product in text ("No nuts listed", "May contain traces of nuts") | Safety decision |
| 10 | Source of the ingredient data (producer, date) | Trust |
| 11 | "Always check the package label" reminder | Legal and safety constraint |
| 12 | Safe substitute for a missing ingredient | Exceptional branch |
| 13 | Two-store combination | Exceptional branch |
| 14 | Location / address | Defines "nearby" |
| 15 | Ready-to-go checklist | End of the task |
| 16 | Call the store | Exceptional branch (outdated data) |
| 17 | How products are checked (help) | Trust, explanation |
| 18 | Saved recipes | Secondary, repeated use |

## Label check

- **Method:** open card sort with the 18 cards above, then a short label comprehension test of the main labels ("Compare stores", "Safe", "May contain traces", "Ready to go").
- **Participants:** three cases, different from the interviewees: P5, P6, P7.

| Participant | Groups they made and their names | Labels they did not understand |
| --- | --- | --- |
| P5 | "Dinner" (ingredient list, saved recipes); "Trip" (stores, distance and hours, stock freshness, location); "Check the jar" (safe product, allergen status, data source, label reminder); "Me" (allergens, "may contain" setting) | "Updated today" - thought the recipe on the label was updated |
| P6 | "What I avoid" (allergens, "may contain" setting, allergen status); "Where to go" (stores with count, missing items, distance, freshness); "What to buy" (safe product, substitutes, checklist) | "4 of 5 safe" - "sounds like you checked four jars for me"; "Updated today" - unsure whether stock or product |
| P7 | "Shop" (stores, hours, distance, call the store); "Take with me" (checklist, safe products); "Settings" (allergens, "may contain", location) | "Ready to go" - expected the store to set the products aside; "May contain traces" - "probably fine then" |

**Lessons learned:** all three kept the **store decision** (stores, distance, freshness) apart from the **product check** (product, allergen status, label) - this confirms the split between 03 Compare stores and 04 Store details. Participants named groups after their goal ('Where to go', 'Take with me'), not after functions; so screen titles state the decision ('Where can you get everything?'). Allergens and the 'may contain' setting were always grouped together → one screen (01). Changed: "Updated today" → "Stock updated today 06:00" (2 of 3 misread it). Kept for the test of homework 8, each misread by 1 of 3: "safe", "Ready to go", "May contain traces".

### Label comprehension check

After the sort, show each label alone and ask "What would you expect to see here?" **before** showing any screen. Note the participant's words separately from my candidate wording. The middle columns are my hypotheses, prepared in advance; the last column is filled from the sessions.

| Current label | Risky reading (hypothesis) | Candidate wording if the risk is confirmed | What participants said |
| --- | --- | --- | --- |
| "4 of 5 safe" | The app guarantees safety, or checked the packs on the shelf | "4 of 5 - no peanuts or tree nuts listed" + the missing item and its reason | P6: "sounds like you checked four jars for me" (1 of 3 risky) → kept, watched in homework 8 |
| "Updated today 06:00" | The label or the recipe was updated, not the stock | "Corner Market · stock reported today 06:00" (whose report, what, when) | P5: "I thought the recipe was updated"; P6 unsure (2 of 3 risky) → changed to "Stock updated today 06:00" |
| "May contain traces" | The same as "contains" or meaningless | "Package warning:" + the original wording | P7: "probably fine then" (1 of 3 risky) → kept, explained by the setting on 01 |
| "Ready to go" | The store has set the products aside (a reservation) | "List saved for Corner Market · nothing is reserved" | P7: "they put it aside for me?" (1 of 3 risky) → kept, watched in homework 8 |

Rule for the result: change a label in the sitemap and the wireframes only if at least two participants read it the risky way; otherwise keep it and note the open question.

## Sitemap

Labels are the working names until the card sort. The shortest path to the main task is marked with ★.

```mermaid
flowchart TD
    H["Home<br>What are you cooking? ★"] --> L["Shopping list ★"]
    H --> A["My allergens"]
    H --> R["Saved recipes"]
    H --> HELP["How we check products"]
    L --> C["Compare stores ★"]
    C --> S["Store details ★"]
    C --> T["Two-store option"]
    S --> SUB["Safe substitutes"]
    S --> G["Ready to go ★"]
    A --> TR["May contain traces setting"]
```

Entry points: the home screen, and "My allergens" on first use (the comparison needs the allergens).

## Main screens and functions

| Screen | Functions it supports |
| --- | --- |
| 01 My allergens | Choose allergens; set how "may contain traces" is treated |
| 02 Shopping list | Add, edit and remove ingredients; start the comparison |
| 03 Compare stores | See nearby stores with safe ingredient count, missing items, distance, data freshness; choose a store |
| 04 Store details | See the safe product for each ingredient with its allergen status and data source; substitutes for missing items |
| 05 Ready to go | Checklist of products for the chosen store, label reminder, directions; states clearly that the list is saved on the phone and nothing is reserved |

## User flow of the main task

Notation: rounded = start / end, rectangle = step, diamond = decision; green end = success, red end = failure.

```mermaid
flowchart TD
    START(["Goal: buy safe ingredients<br>for tonight's recipe"]) --> D1{"Allergens<br>set?"}
    D1 -->|"No"| A1["Set allergens and<br>'may contain' rule"]
    D1 -->|"Yes"| L1["Enter recipe ingredients"]
    A1 --> L1
    L1 --> D2{"All ingredients<br>recognized?"}
    D2 -->|"No"| E1["E1: Suggest matching<br>ingredient names"]
    E1 --> L1
    D2 -->|"Yes"| D3{"Location<br>available?"}
    D3 -->|"No"| E2["E2: Enter address<br>by hand"]
    E2 --> C1
    D3 -->|"Yes"| C1["Compare nearby stores"]
    C1 --> D4{"A store has every<br>ingredient safe?"}
    D4 -->|"Yes"| S1["Open store details,<br>check products"]
    D4 -->|"No"| E3["E3: Show best store,<br>missing items, substitutes<br>and two-store option"]
    E3 --> D5{"Acceptable<br>option?"}
    D5 -->|"Yes"| S1
    D5 -->|"No"| FAIL(["No safe option nearby:<br>list saved for later"])
    S1 --> D7{"Label data<br>available for this pack?"}
    D7 -->|"No"| E5["E5: Mark the item unresolved,<br>keep it in the list, never count it as safe"]
    D7 -->|"Yes"| D6{"Stock data<br>fresher than 24 h?"}
    E5 --> D6
    D6 -->|"No"| E4["E4: Warn about old data,<br>offer 'Call the store'"]
    E4 --> G1
    D6 -->|"Yes"| G1["Save the ready-to-go list"]
    G1 --> END(["Success: ready to go<br>to one store"])
    style END fill:#c8f0c8
    style FAIL fill:#f6c6c6
```

Information needed at the decision points:

- **D4:** for each store the number of safe ingredients, the missing ones, the distance, the data freshness.
- **D5:** the substitute product or the second store, and the extra distance.
- **D6:** the time of the last stock update and its source.
- **D7:** whether the exact pack has label data, and its original wording.

Exceptional states (built on the risks of homeworks 1 and 3): E1 unrecognized ingredient, E2 no location permission, E3 no store has every ingredient, E4 outdated stock data, E5 no label data for a pack (audit A3-A4: the allergen wording can be missing or hard to find).
