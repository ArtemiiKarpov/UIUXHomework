# Findings and fixes

> I've came up with some example test cases as I could not interview anyone for the project due to time/relationship constraints

Ordered by severity (4 critical, 3 serious, 2 moderate, 1 cosmetic): consequence and recoverability first, then frequency. Wording follows the sample ("2 of 3 participants…", not "users…").

## Finding 1 - "5 of 5 ingredients safe" is read as a guarantee

| Field | Content |
| --- | --- |
| Task | T3 (and T2) |
| Observation | 2 of 3 participants (U1, U3) said that nothing has to be checked because the app shows the products as safe. |
| Evidence | U1: "It's safe, the app checked it for me." U3: "It says safe. I thought that's what the app checks." |
| Consequence | The shopper may skip the label at the shelf - with a changed recipe this means a product with their allergen. |
| Assumed cause | The word "safe" in the first, boldest line of the card; the label reminder is a gray note at the bottom of the screen. |
| Alternative interpretation | Participants knew the data was invented and may check labels in real life (in the interviews of homework 2 all four did). |
| Severity | **4** - health consequence, 2 of 3, not recoverable once the label is skipped. |
| Improvement direction | Say what was checked instead of "safe" (e.g. "no peanuts or tree nuts listed") and put the label check next to it. |

## Finding 2 - the stock time is not read as a limit

| Field | Content |
| --- | --- |
| Task | T4 (and T2) |
| Observation | 2 of 3 participants (U1, U3) said the products are on the shelf now; U3 chose Big Supermarket and saved the list without noticing "Stock updated 2 days ago". |
| Evidence | U1: "They have it - it says five of five." U3 scrolled past the warning bar on 04 (screen). U2, the counterexample: "Six this morning is a clue." |
| Consequence | A trip on old stock data: a wasted trip or a second store. |
| Assumed cause | The time is a separate gray line that does not say whose report it is; the warning is on 04, not on the card the decision is made on. |
| Alternative interpretation | In the prototype the times are static; in a real app the participant might have seen them change. |
| Severity | **3** - wasted time, 2 of 3, recoverable by calling the store. |
| Improvement direction | One line that names the store, the event and the time; show the old-data warning already on the card. |

## Finding 3 - saving the list is read as a reservation

| Field | Content |
| --- | --- |
| Task | T5 |
| Observation | 1 of 3 participants (U3) looked for a pick-up time on 05. |
| Evidence | U3: "Will it be waiting when I get there?" |
| Consequence | Wrong expectation at the store; recoverable, no health risk. |
| Assumed cause | "Your list is ready" and the frame name "Ready to go" sound like an order confirmation. |
| Alternative interpretation | U3 often uses click-and-collect and may expect it from any shopping app. |
| Severity | **2** - moderate, recoverable, repeated in three sources. |
| Improvement direction | Name what was saved and say that nothing is reserved. |

## Finding 4 - "Tree nuts" at the bottom of the list is almost missed

| Field | Content |
| --- | --- |
| Task | T1 |
| Observation | 1 of 3 participants (U3) ticked only Peanuts at first and found Tree nuts after re-reading the scenario. |
| Evidence | U3: "Oh - tree nuts too." |
| Consequence | An allergen almost not set; noticed before saving. |
| Assumed cause | The scenario allergens are not on top (deliberately, EU list order), and the list is long. |
| Alternative interpretation | The order was chosen for the test so that the task is not trivial; a real profile is set once and corrected later. |
| Severity | **1** - recovered on their own, before any consequence. |
| Improvement direction | Later: a search field or the most common allergens on top. |

## Selected fixes and justification

| Finding | Fix in the updated prototype | How it supports comprehensibility or accessibility |
| --- | --- | --- |
| 1 | Card and list: "5 of 5 - no peanuts or tree nuts listed"; the label reminder moves under the count | States what the data is (label information), not a promise; the reminder is read at the decision point, in text, not color |
| 2 | Card: "Corner Market · stock reported today 06:00"; old data as "! Stock reported 2 days ago" on the card itself | The line names whose report, what and when; the warning sits where the decision is made, in text with an icon |
| 3 | 05: "List saved for Corner Market" + "Nothing is reserved in the store." | The confirmation names the result of the action and removes the wrong expectation |
